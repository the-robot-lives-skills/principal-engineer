# Worked Example — p99 Latency Regression

*Load when: a real latency regression needs working, when you want to see the performance method applied end-to-end, or when teaching the diagnostic sequence to someone who has read performance.md but never traced a live regression.*

## Scenario

An e-commerce platform's checkout API (`POST /v1/checkout`) regressed over two weeks: p99 went from ~180ms to ~900ms. p50 barely moved (85ms → 95ms). No single deploy explains it; the team has "looked at it twice" and found nothing. Traffic is steady at ~350 rps. The SLO is p99 < 400ms, so this is a hard breach, not noise.

This walkthrough demonstrates the full method from `performance.md`: frame → diagnose → hypothesize → isolate → fix → close the loop.

## Step 1 — Frame the Problem

Before any profiling, pin down what "regressed" means and when it started.

**Questions answered first:**

| Question | Answer | How established |
|---|---|---|
| Which percentile breached? | p99 only; p50 +5% | SLO dashboard, 30-day window |
| When did it start? | Gradual onset over ~10 days, not a step change | Overlaid p99 against deploy markers — no correlation with any single deploy |
| Is it load-correlated? | No — daily traffic pattern unchanged, latency trend independent of it | rps vs. p99 scatter |
| Is it everywhere or one place? | One endpoint cluster (`/v1/checkout` and its two internal dependencies); the rest of the API is flat | Per-endpoint RED dashboards |

The "gradual onset, no deploy explains it" signature matches the *Latency grows over days* row in the Decision Table: memory leak, table bloat, or plan flip — check trends, not snapshots. That biases the whole investigation toward state drift rather than code changes, **but** it stays a hypothesis, not a conclusion. Decision tables rank suspicion; they don't close cases.

**Target restated concretely:** p99 for `/v1/checkout` back under 400ms at 350 rps, verified over 24h, without regressing p50 or error rate.

## Step 2 — Build the Diagnostic Picture

Following the distributed-tracing rule — *trace first, flame graph second* — before touching code.

**2a. RED split per dependency.** The checkout handler calls: auth (internal, ~2ms), pricing service, inventory service, orders DB, payments gateway. Trace-span breakdown of the slow tail:

| Span | Share of p99 request time | Trend |
|---|---|---|
| pricing service call | **~70%** (was ~8%) | Grew with the regression |
| inventory service call | ~10% | Flat |
| orders DB | ~12% | Flat |
| everything else | ~8% | Flat |

The widest span owns the investigation. Everything else is parked — resist the urge to "fix" the flat spans while you're in there.

**2b. Split the pricing span further.** The pricing service itself looks healthy on CPU (30–40% utilization) — so this is not a CPU-bound class. Off-CPU time dominates. The pricing service's own traces show:

- p50 of the pricing call: 6ms (unchanged)
- p99 of the pricing call: 600ms+ and climbing
- Retry count per call: median 1, p99 **4** — retries are firing on the slow calls

That last line is the tell. Retries aren't a cause, they're an *amplifier*: a call that hangs for the timeout gets retried, stacking up to 4× the wall time on the tail. The question becomes: what makes the *pricing service's tail* slow?

**2c. USE scan on the pricing service.** Utilization: CPU 35%, memory 60%, network quiet. Saturation: the service's worker pool queue depth is nonzero ~15% of the time and climbing. Errors: none — this service never returns errors, it just gets slow. A saturated queue with low CPU means workers are blocked on something that isn't compute. Class signature: **IO-bound or lock/contention-bound** (per the Bottleneck Class Taxonomy).

**2d. Off-CPU profile of the pricing service.** `offcputime` (eBPF) over 10 minutes of prod traffic, grouped by wait channel: 78% of blocked time waits on a **database connection acquire**. The pricing service's DB pool is 20 connections; Little's Law check: at 40 rps to this service with the DB call now averaging 400ms (see below), required concurrency is 40 × 0.4 = 16 — right at the pool edge, so any perturbation queues requests behind pool acquisition.

So why did the DB call itself get slow? `pg_stat_statements` trend for the pricing DB: one query family — `SELECT ... FROM price_rules WHERE storefront_id = $1 ORDER BY priority` — went from p99 8ms to p99 350ms over the same two weeks. `EXPLAIN ANALYZE`: the planner flipped from an index scan to a **sequential scan**. The `price_rules` table grew from 200k to 90M rows in two weeks — a new storefront onboarding flow bulk-imports rules and never prunes. Stale statistics + row-count growth = plan flip. This matches the "plan flip" gotcha exactly: *fast at 10k rows, slow at 10M because the planner switched plans; 'it got slow gradually, no deploy explains it.'*

## Step 3 — Hypotheses, Ranked

The evidence chain is strong, but discipline says write the candidate table anyway — it forces you to notice what would falsify each hypothesis, and it's the artifact you review when the fix fails.

| # | Hypothesis | Supporting signature | Falsified by | Verdict |
|---|---|---|---|---|
| H1 | Pricing DB plan flip from table growth | Gradual onset; query-family p99 growth; Seq Scan in EXPLAIN; row count 450× | Index scan present; query p99 flat | **Primary** |
| H2 | Connection pool exhaustion amplifying H1 | Pool queue depth climbing; off-CPU waits on pool acquire; Little's Law math at the edge | Pool queue flat; acquire p50 fine | **Amplifier, not root cause** |
| H3 | Retry storm multiplying tail latency | Retry count p99 = 4 on slow calls; retries stack on timeout | Retries spread evenly; no timeout correlation | **Amplifier, not root cause** |
| H4 | GC pressure in pricing service | — | Memory flat at 60%; GC logs unremarkable | **Discarded** |

**The dead end, honestly recorded (H4):** the initial instinct was GC — "gradual degradation" smells like memory. Half a day went into GC log analysis and an allocation profile before the trace breakdown was pulled. GC pressure was ruled out cleanly (allocation rates flat, pauses < 20ms), but the sequencing was wrong: the trace-first rule would have pointed at the DB in an hour. This is the most common sequencing mistake in practice — reaching for the code-level profiler before the request-path trace. The lesson isn't "GC analysis is bad," it's *follow the span share; profile the widest span's system, not the one you know best*.

## Step 4 — The Root-Cause Chain

Assembled, the chain has three links, and only the first is the disease:

```
price_rules table growth (90M rows, new bulk-import flow, no pruning)
  → planner flips to seq scan; pricing DB query p99: 8ms → 350ms
    → pricing service workers block on DB; pool (20) saturates; queue grows
      → checkout p99 stacks: slow pricing call × retry amplification (up to 4×)
        → checkout p99: 180ms → 900ms
```

Note what this explains that a single-cause story doesn't:

- **Why p50 barely moved**: the median request still hits warm cache / small storefronts whose rule sets are indexed fine. Only large storefronts (and retries) pay the scan.
- **Why no deploy "caused" it**: the causal deploy (bulk-import feature) landed two weeks ago but only degraded the tail *as the table grew*. Deploy-marker overlays show nothing because the damage is a function of data volume and time, not the deploy instant.
- **Why the retry logic mattered**: without retries, p99 would have been ~450ms (breaching but half as bad). Retries converted a degradation into a cliff — the slow call times out, re-enters an already-saturated system, and the re-queue makes the *next* request slower too. Retry-on-timeout into a saturated dependency is self-inflicted load amplification.

## Step 5 — Fix, One Change, Re-measure

**The one change:** `CREATE INDEX CONCURRENTLY idx_price_rules_storefront_priority ON price_rules (storefront_id, priority);` plus `ANALYZE price_rules;`.

Not bundled with: retry tuning, pool resizing, table pruning. Those are real follow-ups but each would muddy attribution. Per the Measurement Method — *change exactly one thing, re-measure under identical load*.

**Verification:**

| Metric | Before | 1h after index | 24h after |
|---|---|---|---|
| price_rules query p99 | 350ms | 4ms | 3ms |
| pricing service pool queue depth | nonzero 15% of intervals | ~0 | ~0 |
| checkout p99 | 900ms | 240ms | 210ms |
| checkout p50 | 95ms | 88ms | 87ms |
| retry count p99 | 4 | 1 | 1 |

p99 landed at 210ms — better than the pre-regression 180ms baseline because the retries stopped firing at all. The retry-amplifier vanished the moment the underlying call was healthy, which confirms the amplifier reading (and confirms we were right not to "fix" retries first: tuning retry policy with the scan still in place would have moved p99 from 900 to ~450 — a "win" that hides the disease).

**Deliberately deferred, with owners:**

| Follow-up | Why deferred | Risk if forgotten |
|---|---|---|
| Cap/prune `price_rules` per storefront | Needs product input on rule lifetime | Regression returns in ~2–3 months as the table regrows |
| Retry budget (circuit breaker) on pricing calls | Behavior change, needs its own rollout + test plan | Next downstream degradation re-amplifies through retries |
| Pool sizing from Little's Law (20 → 25) + alert on acquire wait | Small, but orthogonal to this incident | Next DB slowdown queues again — this time visibly |

## Step 6 — Close the Loop: Guardrails Against the Class

A fixed incident that leaves no guardrail guarantees a repeat. Two guardrails, matched to the two failure classes this incident exposed:

**1. Data-volume-sensitive query detection (the plan-flip class).** The root cause was a query whose plan degrades with row count, invisible to per-deploy checks because no deploy caused it. Guardrails:

- A nightly job runs `EXPLAIN` on the top-50 query families and alerts on plan-shape changes (index scan → seq scan) on tables above 1M rows.
- Table-growth alerting: any table growing > 20%/week gets flagged for a retention/pruning review. `price_rules` would have tripped this *before* the plan flipped — at 200k → 3M rows, weeks earlier.

**2. Tail-latency + retry observability (the amplification class).** The retries that turned 450ms into 900ms were invisible — no dashboard tracked retry counts. Guardrails:

- Retry count per dependency is a first-class RED-adjacent metric; alert when p99 retry count > 2 sustained for 15 min.
- Tail-based sampling (keep 100% of traces over SLO) on the checkout path, so the next tail regression starts with full traces of the slow requests instead of a 1%-sampled blur.
- A per-endpoint latency budget check in CI performance tests for checkout-class endpoints: p99 under synthetic load must stay within 1.5× the recorded baseline, blocking merges that add unmeasured work to the hot path.

## What This Example Teaches

| Principle from performance.md | Where it showed up |
|---|---|
| Trace first, flame graph second | The span-share breakdown found the owner in minutes; the code profiler (GC hunt) cost half a day |
| Bottleneck class taxonomy | Low CPU + queue saturation + off-CPU waits on pool acquire → IO-bound, not compute |
| Little's Law as triage | 40 rps × 400ms ≈ 16 concurrent vs. pool of 20 — the pool was the cliff edge |
| Plan flip gotcha | "Gradual, no deploy explains it" was table growth + stale statistics, not code |
| One change, one measurement | Index-only fix gave clean attribution; retries/pool deliberately deferred |
| Amplifiers hide root causes | Retries doubled the damage; fixing them first would have "worked" and taught nothing |
| Close the loop | Two guardrails matched to the two classes: data-volume detection + tail/retry observability |

The meta-lesson: the regression had *no guilty deploy*, no guilty commit you could revert, and no code bug in the service that was slow. It was a healthy system interacting with a growing dataset through a fragile amplification mechanism (retry-into-saturation). Class-level guardrails — not heroics — are what keep the next instance from taking two weeks to find.
