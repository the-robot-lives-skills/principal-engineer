# Service Readiness & Launch Review

*Load when: someone asks "is this ready for production", "should we launch", "go/no-go", "readiness review", "runbook audit", "launch gate", or "plan failure drills / game days" for a service about to take real traffic.*

The readiness review is the last quality gate between "works on my machine" and "pagers humans at 3am". Its entire value comes from one discipline: **every readiness claim must be backed by evidence — a test run, a metric from a load test, or a rehearsed runbook execution.** A claim without evidence is not a claim; it is a hope, and hopes are not launch criteria.

> For the security gate, see **threat-modeler**. For the observability gate, see this skill's telemetry.md. For deploy mechanics, **devops-engineer**.

## Core Philosophy

1. **Evidence, not vibes.** "The rollback works" means someone executed the rollback recently, in a production-shaped environment, and timed it. If the evidence is stale (> 1 release cycle old), it does not count.
2. **The reviewer is not the author.** Self-review catches typos; it does not catch the assumption the author cannot see. A readiness review needs at least one person (or agent) who did not build the service, empowered to say no.
3. **Gates scale with blast radius.** An internal tool with 5 users and a payment-processing service do not get the same review. Match gate strictness to what happens when it fails (see Launch Tiers).
4. **Readiness is perishable.** A service that passed review 6 months ago and has since changed its storage layer, deploy path, or on-call rotation is *not still ready*. Re-review on material change, not just at birth.
5. **No-go is a success outcome.** A review that finds the missing restore test before launch has paid for itself many times over. Waivers are allowed; silent skips are not.

## The Review Method

### Who reviews

| Role | Responsibility |
|------|----------------|
| Service owner (author) | Assembles the evidence pack; presents per-domain status |
| Principal reviewer (this skill's operator) | Challenges evidence quality; owns the go/no-go recommendation |
| On-call designee (if different) | Confirms they can actually operate it: runbooks readable, alerts actionable |
| Security delegate | Signs the security domain or hands off to threat-modeler process |

For agent-driven reviews: the agent plays reviewer, not advocate. It must actively try to falsify each claim ("show me the runbook execution log"), not summarize the owner's assertions.

### Evidence classes, ranked

| Class | Example | Counts? |
|------|---------|---------|
| Rehearsed execution | "Rolled back in staging 2026-08-28, took 7m40s, log attached" | Yes |
| Measured metric | "Load test at 3x peak: p99 = 180ms, zero 5xx, run `lt-42`" | Yes |
| Inspected artifact | Runbook exists, steps are concrete, rollback section present | Yes, weaker |
| Assertion | "We're pretty sure the failover works" | No |
| Analogy | "The other service uses the same stack and it's fine" | No |

Rule of thumb: **P0/P1 gates require rehearsed execution or measured metrics. Inspected artifacts suffice only for P2 hygiene items.**

### The evidence pack

The owner assembles, before the review:

- Architecture diagram with dependency graph and trust boundaries
- Failure-mode list with mitigations (see Reliability gate)
- Runbook links, with last-rehearsed dates
- Load test report (even a modest one) with methodology
- Deploy + rollback demonstration record
- Backup restore demonstration record
- Alert-to-dashboard-to-runbook chain for each paged alert
- Open risks with owners and deadlines

## Readiness Domains and Gates

Seven domains. Each has gate criteria and a severity classification per item: **P0** (no-go without it), **P1** (no-go unless explicitly waived with owner + deadline), **P2** (track post-launch).

### 1. Reliability

Gate question: *when components fail, does the service degrade gracefully instead of falling over?*

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Failure-mode enumeration | Every external dependency (DB, cache, queue, auth, third-party API) has a documented failure behavior: what the user sees, what the system does | P0 |
| Dependency fault tree | For each P0 dependency: what happens on timeout, on error-rate spike, on full outage. No "it will be fine" branches | P0 |
| Graceful degradation defined | Explicit list of degraded modes (read-only mode, cached responses, feature off) and the trigger for each | P1 |
| Timeouts + retries on every external call | Bounded, with jitter; retry budget capped so a dependency outage cannot amplify load (retry storm) | P0 |
| Circuit breakers on risky dependencies | Trip thresholds stated; open-state behavior user-visible and intentional | P1 |
| Single points of death | Known SPOFs listed and either eliminated or accepted in writing (including: the one database, the one region, the one person who understands the queue) | P1 |
| Restart safety | Kill any pod/instance at any time: no data loss, no stuck locks, in-flight requests resolve or fail cleanly | P0 |

Fault-tree shortcut: for each dependency ask the four questions — *What if it's slow? What if it's down? What if it returns garbage? What if it recovers while we're degraded?* Most incidents are one of these four, mishandled.

### 2. Operability

Gate question: *can the on-call person — who did not write this service — diagnose and fix it at 3am?*

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Runbooks for every paged alert | Each alert's notification links to a runbook with: what it means, how to confirm, how to mitigate, how to escalate | P0 |
| Runbooks rehearsed | The top 3 most-likely runbooks have been executed (staging or drill), with dates | P0 |
| Deploy proven in staging | Full deploy executed end-to-end in a production-shaped environment, including config/secrets wiring | P0 |
| Rollback proven and timed | Rollback executed, duration measured, target: < 10 min; includes schema rollback story if migrations are involved | P0 |
| Config and secrets | All config externalized; secrets via the secret manager; no launch-day "paste the API key into the pod" steps; document what env changes require restart vs hot-reload | P0 |
| Deploy is boring | Single command / automated pipeline; no 14-step wiki page with "ask Dave about step 9" | P1 |
| Access and break-glass | On-call has documented access to prod (logs, DB read, admin console) and a break-glass path that is audited | P1 |

A runbook that has never been run is a draft. Mark untested runbooks clearly and rehearse the top ones before launch — drills are cheaper than incidents.

### 3. Capacity

Gate question: *do we know how much traffic this handles, and what happens just past that?*

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Load model | Stated expected peak (RPS, concurrent users, queue depth, data growth/month) with the source of the estimate | P0 |
| Load test at headroom | Tested at ~1.4x expected peak; record p50/p95/p99 and error rate at that load | P0 |
| Headroom policy | At peak, utilization targets: CPU < 60%, DB connections < 70% of pool, queue depth bounded. 40% headroom at the p99 target is the default bar | P1 |
| Scaling triggers defined | What metric trips scale-out, what the ceiling is (max replicas, DB size, rate limits), and what happens at the ceiling | P1 |
| Bottleneck known | The team can name the first thing to fall over under 2x load. If nobody knows, that is the finding | P1 |
| Cost at scale | Estimated monthly cost at 1x and 10x traffic; no surprises 10x | P2 |

Numbers to anchor against: a load test without p99 and error rate is a smoke test wearing a lab coat. And a service that has never been load-tested should not claim a capacity number at all — expected peak gets marked "unvalidated" and the headroom bar doubles until measured.

### 4. Observability

Gate question: *if this breaks tonight, does anyone know within minutes, and can they tell where?*

Full method lives in this skill's `telemetry.md`. The launch gate itself:

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Golden signals wired | Latency, traffic, errors, saturation — per service, dashboards exist | P0 |
| Alerts actionable | Every paging alert: has a runbook, fires within minutes of real user impact, and was test-fired (not just configured) | P0 |
| No alert = no launch | For each user-visible failure mode from the fault tree: something detects it. Silent failure modes are P0 findings | P0 |
| Request tracing | Cross-service requests carry trace IDs; a slow request can be followed across boundaries | P1 |
| Dashboard rehearsed | The on-call has opened the dashboard during the drill, not just received the link | P1 |

Anti-pattern to reject in review: "we'll add dashboards after launch, once we know what matters." You learn what matters *from* the dashboards; launching blind means your first incident is also your first instrumentation session, under pressure.

### 5. Security posture

Gate question: *has the attack surface been modeled and the top risks mitigated or accepted?*

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Threat model exists | STRIDE-level pass over the architecture; trust boundaries drawn; top threats dispositioned | P0 |
| AuthN/AuthZ on every surface | No unauthenticated endpoints that aren't deliberately public; authorization checked server-side, per-request | P0 |
| Secrets hygiene | No secrets in code, logs, or images; rotation path exists | P0 |
| Input validation at boundaries | Untrusted input validated at every trust boundary (query, body, headers, file uploads, webhooks) | P0 |
| Dependency posture | No known-critical CVEs in the shipped dependency set; scanning wired into CI | P1 |
| Data classification | PII/financial data identified; access logged where required; retention defined | P1 |

> For the full threat-modeling method — STRIDE per element, trust-boundary analysis, risk ranking, and abuse cases — see **threat-modeler**. This gate checks that the work was done; that skill owns how to do it.

### 6. Data safety

Gate question: *if we lose the database right now, what is the actual damage, in numbers?*

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Backup/restore PROVEN | A restore was executed into a clean environment recently; record RTO (time to restore) and RPO (data-loss window) as measured numbers, not backup-config folklore | P0 |
| RPO stated and accepted | "We lose at most N minutes of data" — stated, matches business tolerance, backup schedule actually delivers it | P0 |
| Migration rollback story | Every migration ships with a tested down-path or an explicit forward-fix plan; expand-contract pattern for risky changes | P0 |
| Data deletion safety | Soft-delete or trash window for destructive operations where the domain allows; hard deletes audited | P1 |
| Point-in-time recovery | Enabled where the storage supports it; tested for the primary datastore | P1 |
| Cross-region/cross-AZ posture | Known and accepted: single-AZ is acceptable for some tiers, but it must be a decision, not an accident | P1 |

The single most common P0 finding in readiness reviews: **backups exist, restores do not.** An untested backup is a rumor. Schedule the restore drill; measure the clock.

### 7. Failure drills

Gate question: *have we watched this thing fail on purpose, at least once?*

| Gate item | Bar | Sev |
|-----------|-----|-----|
| Top-3 chaos scenarios drilled | Ranked by (likelihood × blast radius); at least the top 3 executed in staging: dependency outage, pod kill during traffic, DB failover | P0 for GA tier |
| Kill-switch inventory | Every risky capability (feature, integration, worker) has a documented off-switch: feature flag, config, or deploy-level disable — and flipping it was tested | P0 |
| Game day scheduled | Post-launch game day on the calendar for the remaining scenarios | P1 |
| Degradation drill | Force a degraded mode (dependency down) and verify the user experience matches the documented graceful-degradation behavior | P1 |
| Alert-to-action drill | Fire a synthetic alert; measure: time to page, time on-call identifies cause, time to mitigation. Gaps feed the runbook backlog | P1 |

Scenario ranking heuristic: score each scenario `likelihood (1-5) × blast radius (1-5)`; drill everything scoring ≥ 12 before GA, ≥ 9 before limited launch. Dependency outage and datastore failover almost always make the cut.

## Launch Tiers

Gate strictness escalates with exposure. Define the tier *before* the review so the owner knows the bar.

| Tier | Exposure | Gate bar |
|------|----------|----------|
| **Internal beta** | Team + invited users; data is disposable or synthetic | Reliability P0s + deploy/rollback proven + basic dashboards. Failure drills optional. |
| **Limited launch** | Real users, real data, capped (allowlist, % of traffic, single region) | All P0s across domains + top-3 drills at score ≥ 9 + capacity tested at expected limited peak |
| **GA** | Uncontrolled traffic, full data, on-call engaged | All P0s + all P1s waived-or-done + full drill set + game day scheduled + on-call handoff complete |

Promotion between tiers is itself a mini-review: what changed since the last tier, and is the evidence still valid?

## Go/No-Go Decision

The review outputs one of three verdicts per domain — PASS, FAIL, WAIVED (waiver = named owner + compensating action + deadline). The service-level decision:

| Situation | Verdict |
|-----------|---------|
| All P0s pass, P1s pass or waived with owners | **GO** |
| Any P0 fails, but a compensating control exists and the risk is accepted by a named owner with a deadline | **CONDITIONAL GO** — launch at a *lower tier* than requested, never a higher one |
| Any P0 fails with no compensating control, or evidence quality is assertion-class on a P0 | **NO-GO** |

Hard rules:

- A waiver on a P0 without a compensating action is not a waiver; it is a skip. Reject it.
- "We'll fix it in week 1 post-launch" is a conditional-go argument only if the launch tier is capped enough that the failure mode can't hit everyone at once.
- The reviewer recommends; the service owner's org decides. But a reviewer who cannot say "no-go" is decoration — if political pressure removes the reviewer's ability to reject evidence, the review is theater and should be cancelled honestly rather than performed.

Use `assets/readiness-review-checklist.md` as the fillable instrument; it mirrors these domains and forces an evidence link per item.

## Day-2 Obligations

Launch is not the end of readiness; several obligations only *exist* after launch. Agree on them during the review and put owners on them:

| Obligation | Window | Bar |
|-----------|--------|-----|
| On-call handoff | Before GA | Rotation staffed, escalation chain documented, on-call walked the runbooks, shadowed a drill |
| Post-launch stability watch | First 1–2 weeks | Elevated monitoring; owner reviews dashboards daily; error budget consumption tracked (see telemetry.md) |
| Cost review | 2 weeks | Actual spend vs estimate; alert wired on cost anomaly if the service is expensive |
| Backlog triage of P2 findings | 2 weeks | Every P2 from the review ticketed with an owner, or consciously dropped in writing |
| Game day | 30 days | First production game day on the remaining drill scenarios |
| Deprovision plan | Documented at launch | How to turn this off cleanly: data export path, DNS/chart teardown, downstream dependents notified. Every service dies eventually; the plan is cheap now, painful later |

## Anti-Patterns

- **Launch first, alert later.** The most common fatal pattern. Unmonitored launches convert every bug into a user report — the slowest, most expensive detection channel that exists.
- **Backup without restore test.** Backups are a config; restores are a capability. Only one of them saves you, and it's only real if it's been rehearsed.
- **Untested runbooks.** A runbook nobody has executed is a first draft with delusions. Rehearse the top three; date-stamp them.
- **Review by author, for author.** Self-review passes on the assumption that cannot be seen. Get an outside reviewer or admit there was no review.
- **Checklist theater.** Ticking boxes from assertions ("I'm confident auth is fine") to reach GO. The checklist's only product is evidence quality; faking it converts the gate into a liability shield.
- **Big-bang GA from internal beta.** Skipping the limited tier throws away the cheapest risk-reduction instrument available. Stage the exposure; stage the risk.
- **Readiness as a birth certificate.** One review at creation, never again, while the service accrues deploys, dependency changes, and staff turnover. Re-review on material change or on a fixed cadence (quarterly for tier-1 services).
- **Waiver graveyard.** Conditional-GO waivers with no owners or deadlines. If nobody owns the gap, the gap is permanent — treat ownerless waivers as open P0s.
- **Evidence rot between review and launch.** GO is granted on Monday; the storage layer changes on Wednesday; launch happens Friday. The verdict is bound to the evidence pack's commit/date — material change after review means re-review of the affected domains only, not the whole ceremony.
- **Tier inflation under deadline pressure.** Requesting GA when the evidence supports limited launch because "the date is fixed." The date is not evidence; the tier follows the blast radius.

## Common Findings Ledger

The same findings recur across reviews. Calibrate against them; if your evidence pack contains one of these, expect it to be challenged.

| Finding | Typical severity | Why it recurs |
|---------|------------------|---------------|
| Backups configured, restore never executed | P0 (Data Safety) | Backup jobs succeed silently for months; nobody notices the backup is unrestorable until the incident |
| Rollback untested because "we haven't needed it" | P0 (Operability) | Rollback bit-rots with every migration and config change; the first real attempt happens during the outage |
| Alerts configured, never test-fired | P0 (Observability) | Miswired routing, exhausted notification quotas, and silences discovered only when a real page fails to arrive |
| Load model = "we guessed a number" | P1 (Capacity) | Expected peak with no source produces headroom theater; mark it unvalidated and test anyway |
| Auth tested for the happy path only | P0 (Security) | Horizontal authz (user A reading user B's resources) is the most common exploitable gap and the least exercised |
| One person is the runbook | P1 (Operability) | The runbook exists in someone's head; review asks "could the on-call designee execute this without that person present?" |
| Retry policy: unlimited retries, no jitter | P0 (Reliability) | Converts a dependency slowdown into a self-inflicted outage; check every integration, not just the famous one |
| Migration has no down-path and no forward-fix plan | P0 (Data Safety) | "We'd fix forward" without a written plan is a hope; the plan must name the fix and who executes it |
| Dashboards exist, on-call never opened them | P1 (Observability) | Dashboard literacy is part of readiness; a 3am operator should not be learning the layout during an incident |
| Waivers from the previous review still open | P1 (Process) | Prior conditional-gos without closed dates indicate the review process is being gamed; re-audit them first |

## Review-of-Review (self-check for the reviewer)

Before signing the recommendation, the reviewer asks themselves:

1. Did I falsify at least the P0 claims, or did I accept summaries? (Spot-check two evidence links at random.)
2. Is every waiver owned, dated, and compensated?
3. Does the proposed launch tier match the actual blast radius, or the org's impatience?
4. Would the on-call designee, reading this evidence pack cold, know what to do at 3am?
5. Is there any domain where evidence quality quietly degraded from "rehearsed execution" to "assertion" between the draft pack and this meeting?
