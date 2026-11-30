# Telemetry & Observability

*Load when: designing dashboards or alerts, defining SLOs, choosing a sampling strategy, fighting a cardinality explosion, cutting alert fatigue, tracing requests across services, deciding what to instrument — or when averages look fine but users report slowness.*

---

## Core Philosophy

1. **Telemetry is an API, not a log pile.** Signals are queried by strangers at 3am under incident stress. Design their schema, names, and units like a public interface — because they are.
2. **Instrument the contract.** Emit signals at boundaries you own: request ingress, RPC edges, queue produce/consume, DB round-trips. Interior function-level telemetry is profiler territory, not monitoring.
3. **Every metric costs cardinality; every alert costs attention.** Both budgets are finite and spent silently. The engineer who adds a label without checking the multiplier is spending someone's pager.
4. **SLIs measure the user's experience, not the machine's.** CPU is 40% means nothing. "p99 of successful checkout requests < 400ms" means something.
5. **If it isn't alertable, it isn't observability — it's forensics.** Dashboards answer "what is happening"; alerts answer "does anyone need to act now." Design each for its job.

---

## The Three Pillars — When to Use Which

| Signal | Answers | Cardinality tolerance | Retention profile | Failure mode when abused |
|---|---|---|---|---|
| **Metrics** | "How much / how often / how fast?" — pre-aggregated | Low (each label value costs forever) | Months, cheap | Cardinality explosion kills the TSDB |
| **Traces** | "Where did the time/budget go in THIS request?" — per-request path | High (one trace per request is fine) | Days, expensive | Sampling always-on = cost blowout; never-on = blind |
| **Logs** | "What exactly happened, with context?" — event records | Medium (index cost, not label cost) | Weeks, medium | Grep- archaeology replacing metrics; cost per GB |

Rule of thumb: **alert on metrics, debug with traces, explain with logs.** A signal type used for the wrong job is the root cause of most observability cost overruns.

---

## Metrics

### RED for services, USE for resources

| Framework | Scope | The three questions |
|---|---|---|
| **RED** (rate, errors, duration) | Every service / endpoint you own | Requests/sec? Error rate? Latency distribution? |
| **USE** (utilization, saturation, errors) | Every resource (DB, queue, disk, connection pool) | How busy? How backed up? Failing how often? |

Every service gets RED by default before anything bespoke. Every managed resource (Postgres, Valkey, queue) gets USE. Everything else is optional and must justify its cardinality.

### Counter vs gauge vs histogram — discipline

| Type | Use for | Never use for |
|---|---|---|
| **Counter** (monotonic) | Totals: requests, bytes, errors, jobs completed | Values that can decrease (in-flight count, queue depth) |
| **Gauge** | Point-in-time state: queue depth, connections, cache size, temperature | Things you sum or take rates of |
| **Histogram** | Latency/duration distributions: request time, job time | Counts, gauges, anything without a meaningful unit |
| **Summary** (client-side quantiles) | Only when you cannot aggregate histograms across instances | Anything multi-instance — quantiles don't aggregate |

Non-negotiables:
- **Histogram buckets are a design decision.** Default buckets are tuned for ~1s web latencies. For a fast internal API (`<20ms`), defaults put 90% of requests in one bucket — p99 becomes unreadable. Define buckets from your SLO: if the target is 300ms, you need resolution around 100/200/300/500ms, and a bucket edge exactly at the SLO threshold so `bucket_le(slo)` is a single query.
- **Counters for errors must be labeled by class** (`error_kind=timeout|validation|upstream|auth`), not just a total. "Errors went up" is not a debugging starting point.

### Cardinality budget (the numbers)

Every label value combination creates a time series that lives as long as the metric. Budget like memory:

| Rule | Number |
|---|---|
| Max series per metric | ~10k (10–100 ok, 1k investigate, 10k alarm) |
| Max cardinality of a single label | ~100 values (users, IDs, URLs are banned) |
| Max labels per metric | 3–4. Each label multiplies: `endpoint(50) × method(5) × status(5) = 1250` series |
| Banned label dimensions | user IDs, email, session IDs, full URLs (truncate/route-template), instance-specific UUIDs, unbounded error messages |
| Unbounded-value escape hatch | Hash to a capped set (`endpoint_group`, `error_class`) and put the raw value in a log/trace attribute |

**Cardinality incident drill:** when a TSDB OOMs or queries crawl, `topk(10, count by (__name__)({__name__=~".+"}))` finds the offending metric; fix the label, don't delete the dashboard.

---

## Traces

### Span design

- **One span per boundary you own**: ingress handler, outbound RPC, DB query, queue publish/consume, cache get/set-aside. Not per function.
- **Span name = operation name, not the URL with IDs.** `GET /orders/:id` not `GET /orders/9f8a...` — otherwise the trace UI becomes a unique-string landfill and grouping dies.
- **Attributes carry the specifics** (`order.id`, `user.tier`), names carry the shape. The same rule as cardinality: high-dimension data lives in attributes (sampled away cheaply), not in identity.
- **Every span that can fail records the error with kind + description.** A trace where the failing span isn't marked failed is decoration.

### Sampling — head vs tail

| Strategy | Mechanism | Use when | Trap |
|---|---|---|---|
| **Head-based** | Decide at trace root; whole trace kept or dropped | Cost control, steady state | Drops the slow/failed traces you needed — unless you keep 100% of errors |
| **Tail-based** | Collector buffers the full trace, decides after completion | SLO debugging, latency outliers, error root-cause | Collector buffering cost; adds latency to trace availability |
| **Parent-based** | Sampling decision inherited from root | Default propagation mode | Forgetting to set it → inconsistent partial traces |

Production default that works: **head-based at 1–10% + keep 100% of errors and 100% above the p99 latency threshold; tail-based in staging.** Trace volume is dominated by successful fast requests, which are also the least informative — do not pay to store them.

Concrete starting point: 5% head sample, `error` overridden to always-sample, plus 100% for requests slower than your SLO threshold. Adjust from trace cost per GB/day, not vibes.

### Propagation across queues

Trace context must survive async hops or every consumer looks like a root cause with no parents:

- Propagate W3C `traceparent`/`tracestate` **inside the message payload** (header attribute), not in transport-only metadata that intermediate hops strip.
- Consumers create a **consumer span linked to** (not child of) the producer span — async work isn't causally synchronous.
- Batch consumers: one span per batch + link each message's original context. Do not fork one trace into N children; links keep causality honest.
- Without propagation, you get N disconnected traces per message and cross-service latency attribution is impossible — this is the single most common tracing setup failure.

---

## Logs

### Structured or it didn't happen

- **One-line JSON (or logfmt) with a stable schema.** Multi-line stack traces: emit as a single field (`error.stack`) with newlines escaped — log shippers split on newlines and orphan everything after line one.
- Required fields on every entry: `timestamp` (ISO8601, UTC, ms precision), `level`, `message`, `service`, `trace_id`, `span_id`. Add `request_id` if trace context is not yet universal.
- **`trace_id` in every log line is the highest-ROI logging change in existence.** It converts grep into a join key against traces.

### Levels doctrine

| Level | Meaning | Pages? | Discipline |
|---|---|---|---|
| `error` | Operation failed; user-visible or data-affecting | Rarely (via SLO burn, not log volume) | Must be actionable. If you can't act, it's `warn` |
| `warn` | Degraded, retried, fell back; will self-heal or needs attention soon | No | Retry-successes, fallbacks, near-limits |
| `info` | Business-significant events: request served, job done, deploy started | No | Per-request logging at `info` is the classic volume killer — sample or drop to `debug` |
| `debug` | Everything else | No | Off in prod by default; dynamic per-request toggle ("this trace_id is in debug") is worth building |

Anti-patterns: logging-and-swallowing (an error caught and logged at `warn` with no re-raise), `error` for expected 4xx client behavior (that's a metric, not a log), and PII in log fields (emails, tokens, addresses — scrub at the emit boundary; log processors downstream are not a compliance strategy).

---

## SLO Engineering

### SLI selection

Pick SLIs from the **user journey**, one per critical journey, at the boundary users hit:

| Journey | SLI | Typical target |
|---|---|---|
| Synchronous API | Fraction of requests < threshold AND non-5xx | p99 < 300–500ms, 99.9% |
| Web page load | LCP < 2.5s (real-user monitoring, not lab) | 75th percentile of loads (Google's framing) |
| Async job | Processing lag + success rate | p95 lag < 5 min, 99.5% success |
| Queue pipeline | End-to-end produce→consume latency | p95 < 60s |

Rules: **measure at the consumer edge** (LB/ingress, not the app pod — pods exclude the queueing you most need to see); **exclude what the client caused** (4xx from bad requests isn't your outage); **server-side success ratio** (non-5xx / total) is the simplest honest availability SLI.

### Error budgets and burn-rate alerting

Budget = 1 − SLO target. At 99.9%, you may fail 0.1% of requests over the window (28min/month of full outage, or far more partial degradation). The budget is spent by change, not by malice — treat burn as a prioritized work item, not a blame artifact.

**Multi-window burn-rate alerting** (the Google SRE workbook shape — one rule covers fast and slow burns):

| Alert | Burn rate | Long window | Short window | Budget consumed (30d) | Severity |
|---|---|---|---|---|---|
| Fast burn | 14.4× | 1h | 5m | 2% in 1h | **Page** (would exhaust 30d budget in 2 days) |
| Slow burn | 6× | 6h | 30m | 5% in 6h | **Page** |
| Ticket-tier | 3× | 24h | 2h | 10% in 24h | Ticket, next business day |
| Trend-tier | 1× | 3d | 6h | Budget on track to exhaust | Ticket / capacity review |

Both windows must burn for the alert to fire (the short window suppresses flapping; the long window prevents 5-minute spikes from paging). **A service with a healthy budget should page at most ~1–2×/month.** More than that means the SLO is wrong or the system is — fix one of them; do not normalize the pager.

**Page vs ticket decision:** Page only if (a) the error budget is actively burning fast AND (b) a human can change the outcome in the next 30 minutes. If no human action can help (batch job failure with auto-retry, degraded region with failover already running), it's a ticket or a metric — paging an operator to watch a self-healing system trains them to ignore pages.

---

## OpenTelemetry in Practice

### SDK vs auto-instrumentation

| Approach | When | Trade-off |
|---|---|---|
| **Auto-instrumentation** (agent/zero-code) | Frameworks with known boundaries: HTTP servers/clients, gRPC, DB drivers, queues | Free coverage; generic span names; no business context |
| **Manual spans** | Business operations, batch units, cache logic, anything auto-instrumentation misses | Full control; requires discipline to keep naming consistent |
| **Hybrid (the default)** | Auto for the transport skeleton + 2–5 hand-written spans for the business core | Best value; ship this |

### Collector topology

Run the OTel Collector as an agent (sidecar/DaemonSet) → gateway (per-cluster) → vendor:

- **Agent layer**: tail-sampling, sensitive-attribute scrubbing, retry/backpressure. Keep tail sampling here where the full trace is visible.
- **Gateway layer**: batching, tenant routing, vendor failover. Vendor-independent pipeline means switching backends is config, not a fleet redeploy.
- Collector must apply **backpressure**: a vendor outage should buffer and drop old batches, never block application threads. Test this by pointing at a dead endpoint in staging.

### What NOT to instrument

- **Health checks and readiness probes** — pure cardinality and trace noise; drop at the agent.
- **High-frequency internal getters** — profiler territory.
- **Payload bodies** — PII liability + cost; attributes with IDs and sizes only.
- **Everything "just in case"** — unqueried signals are stored cost with zero decision value. Instrument for the question you expect to ask at 3am.

---

## Dashboards

### The 4-plot service dashboard

Every service gets one dashboard with exactly these four panels, in this order. Resist adding more — the dashboard is for triage, not art.

| # | Panel | Content | Question answered |
|---|---|---|---|
| 1 | **SLO burn** | Burn rate now + budget remaining this window | "Are we currently failing users?" |
| 2 | **RED** | Request rate, error rate by class, latency p50/p95/p99 | "What is the shape of the problem?" |
| 3 | **Saturation** | The 1–2 resources closest to their limit (pool exhaustion, queue depth, CPU throttling) | "What's about to break next?" |
| 4 | **Dependents/dependencies** | Upstream call rate + downstream latency/error overlay | "Is it us or them?" |

Below the fold: deploy markers on every panel (annotations at deploy timestamps — 80% of "sudden" regressions correlate with a deploy within the hour), and links from panels to the trace query for that slice (metric → exemplar → trace is the triage superpower if your stack supports it).

### Dashboard rules

- **Percentiles only, never averages** — see anti-patterns.
- **Per-panel time-range discipline**: burn rate at 1h/6h; RED at 3h; saturation at 6h. Mismatched ranges on one page cause false correlation.
- **One owner per dashboard** (team, not person). Dashboards without owners rot into broken queries that train people to not look.
- **Mirror the golden panels fleet-wide** — identical panel definitions across services via template/JSON export, so muscle memory transfers at 3am. A service's unique dashboard is a novelty; a fleet-standard dashboard is a tool.

---

## Alert Anti-Patterns

### Averages hiding p99

A mean latency of 80ms is compatible with 2% of users waiting 8s — and 2% of a million requests a day is 20,000 bad experiences. Averages also hide bimodality (cache hit 5ms / miss 800ms averages to something no request ever experienced). **Never alert on, dashboard-primary, or SLO a mean latency.** Histogram quantiles only. If your current stack can't do quantiles, that is the upgrade.

### Alert fatigue math

| Symptom | Cause | Fix |
|---|---|---|
| >2 pages/week per on-call | Threshold alerts (CPU>80%), non-actionable pages | Replace every static-threshold alert with an SLO burn-rate alert; delete the rest |
| Acknowledge-without-action rate >50% | Alerts firing on self-healing transients | Require the dual long+short window; add `for:` duration |
| Alerts nobody owns | Legacy alerts from dead services | Quarterly alert audit: every alert has an owner + a runbook link or it gets deleted |
| "Alert" channel nobody reads | Email/log-pattern alerts | If it wouldn't wake anyone, it's a dashboard, not an alert |

The budget that matters: **each page costs ~10–30 min of on-call context-switch and a slice of trust.** An alert that has fired 10 times without action has negative value — it has taught the on-call that alerts are ignorable, and that lesson transfers to the next real page.

### Cardinality explosion (revisited as an alert problem)

Alerts like `error_rate{service} > 0` where `service` has 400 values, or `for`-less alerts on per-instance metrics, fan out one page per instance. Alert on **aggregated, service-level** series; drill into per-instance only after paging. `sum(rate(...)) by (service)` in the alert expression, always.

### Other failure classes seen in the wild

| Failure class | Signature | Prevention |
|---|---|---|
| Silent telemetry gap | "No data" mistaken for "all good" | Absence-of-data alerts on your own instrumentation (deadman switch per critical pipeline) |
| Tracing with no propagation | Every service's traces are roots; queue attribution impossible | Enforce context propagation in the message contract; integration-test it |
| Log-volume cost spiral | Bill doubles after a `printf` debug loop ships | Per-service log-rate SLO + drop rules at the collector for `debug` in prod |
| Metric rename breaks everything | Dashboard + 14 alerts silently zeroed | Treat metric names as API: deprecate-and-dual-emit for one release cycle, never rename in place |
| SLO theater | 99.99% target on a service nobody measured incidents for | Targets come from user-tolerance + incident history, not round numbers |

---

## Quick Start: Instrumenting a New Service

1. **Define the SLI/SLO first** — one user journey, one number, one budget. Everything downstream keys off it.
2. **Auto-instrument** transport (HTTP/gRPC/DB/queue) via OTel; set `parent-based` sampling, 5% head + always-error.
3. **Add RED metrics** at ingress (histogram with buckets spanning your SLO threshold), counters labeled with `error_kind`.
4. **Wire trace context into queue messages** (W3C headers in payload) and write the consumer-span-with-links pattern once as shared library code.
5. **Structured logs** with `trace_id` on every line; scrub PII at emit.
6. **Build the 4-plot dashboard** from the fleet template; add deploy annotations.
7. **Create the two burn-rate alerts** (14.4×/1h+5m, 6×/6h+30m) with runbook links; nothing else pages.
8. **Prove it**: run one game-day (kill a dependency, add latency) in staging and confirm you can find the failure via dashboard → trace → log in under 5 minutes. If not, the instrumentation isn't done.

---

## Anti-Pattern Summary

| Anti-pattern | Why it hurts | Do instead |
|---|---|---|
| Averaging latencies | Hides tail suffering + bimodality | Histogram quantiles at p50/p95/p99 |
| Labeling metrics with IDs/URLs | Cardinality kills the TSDB | Cap via grouping labels; raw IDs in traces/logs |
| Static-threshold alerts (CPU, memory) | Fire without user impact | SLO burn-rate alerting only |
| Per-request `info` logging | Volume cost, signal drowned | Sample; business events only at `info` |
| Head-sampling without error override | Blind exactly when you need sight | Always keep errors + slow traces |
| Traces that stop at the queue boundary | Consumer unattributable | Context propagation in message payload |
| One giant service dashboard | Nothing findable under stress | Fleet-standard 4-plot template |
| Instrumenting everything "just in case" | Cost with no decision value | Boundaries you own + the SLO you defined |
