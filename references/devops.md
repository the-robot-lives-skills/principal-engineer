# Delivery Engineering

*Load when: designing deploy strategy or progressive rollout, reviewing IaC architecture, choosing branch/repo strategy, feature flag rollout or flag-debt cleanup, environment sprawl, on-call design, error-budget or incident process questions.*

> For pipeline speed mechanics (parallel builds, Docker layer caching, smoke-tier gating), see **devops-engineer**. For in-cluster k8s operations, see **kubernetes-engineer**. This section holds the architecture-level delivery decisions above those mechanics.

## Core Doctrine

1. **Every change ships through the same path.** One pipeline, one gate ladder, one rollback story. "Special deploys" for emergencies are the mutation that eventually breaks the normal path. Emergency path = normal path with the humans paged, not a side door.
2. **Deploy != release.** Decouple them with flags and progressive rollout. A deploy is a logistics event; a release is a product decision. Teams that fuse them lose both speed and safety.
3. **Blast radius is a design parameter, not an accident.** Partition state, infra, and rollouts so the maximum credible loss from any single mistake is bounded and named *before* it happens.
4. **The pipeline encodes policy.** Gates, owners, and sign-offs live in pipeline config, reviewable and versioned — not in wikis, tribal memory, or a manager's inbox.
5. **Production is the only environment that tells the truth.** Everything before it is a smoke screen with declining fidelity; invest accordingly (staging fidelity) and never let pre-prod confidence substitute for production observability.

## CI vs CD vs Runtime Admission

Draw the boundary by *who can veto and when*:

| Stage | Question it answers | Typical gates | Owner |
|---|---|---|---|
| CI (pre-merge) | "Is this change correct in isolation?" | Lint, unit/smoke tests, static analysis, license check | Author |
| CD (post-merge, pre-prod) | "Does this change work as a deployed system?" | Integration/E2E tier, image provenance scan, staging soak | Team |
| Runtime admission (in prod) | "Is this change safe *right now*, given live signals?" | Error-budget check, SLO burn gate, manual approval for risky tiers, canary analysis | On-call / service owner |

Rules of thumb:

- Anything deterministic and <10 min belongs in CI. Anything needing a deployed system belongs to CD. Anything needing *live traffic judgment* belongs to runtime admission — do not fake it with more staging tests.
- If a gate cannot fail (nobody remembers the last failure, or failures are auto-retried into green), delete it. A gate that cannot fail is latency.
- Approvals: one qualified human review pre-merge; post-merge approvals only for genuinely irreversible actions (schema-dropping migrations, prod data mutation, cert/key rotation). Approval chains beyond that are risk transfer, not risk reduction.

## Branch and Repo Strategy

| Choice | Use when | Pay the cost of |
|---|---|---|
| Trunk-based, short-lived branches (<2 days) | You can deploy every merge; flags hide unfinished work | Discipline: incomplete features must compile and be flag-off |
| Long-lived feature branches | Regulated sign-off per feature, or integration cost is genuinely low | Merge debt grows superlinearly after ~1 week; rebase tax; "big bang" releases |
| Release branches / cherry-pick model | Versioned on-prem or mobile-style releases | Backport burden; drift between supported versions; needs automated cherry-pick CI |
| Monorepo | Shared tooling, atomic cross-service changes, one team owning build infra | Scale of CI (needs remote cache + affected-target selection), repo-level access control is coarse |
| Polyrepo | Independent teams, independent release cadences, external consumers | Version-lock management, cross-repo change coordination, discovery cost |

Opinionated defaults: trunk-based + monorepo *unless* organizational boundaries argue otherwise. The most common failure is polyrepo fragmentation without independent teams — all the coordination cost, none of the autonomy.

Consequences to accept up front:

- Trunk-based requires feature flags for anything spanning >1 day. No flags, no trunk.
- Monorepo CI must select affected targets; "build everything on every push" dies at roughly 50+ services.
- Polyrepo requires a compatibility contract (semver, API tests as consumer contracts) or every cross-repo change becomes a human email thread.

## IaC Principles

- **State ownership is exclusive.** Exactly one system owns the truth for each resource class (Terraform state, k8s manifests via GitOps, DB schema via migration tool). Two writers to the same state = guaranteed drift. If a human must fix something by hand, the fix is: hand-fix *and* encode it in the owning system in the same incident.
- **Drift doctrine:** detect continuously (scheduled plan against live state), alert on drift, and reconcile toward *code* — never "import reality as new truth" as a first resort. Silent drift is how "the pipeline is green" and "production is broken" stop being correlated.
- **Module boundaries:** a module is a unit of *blast radius and ownership*, not of DRY. Split when ownership, change cadence, or state size diverge — not to reduce copy-paste. One state per team/domain boundary; never one global state. State operations are serialized (locking) and state files are treated as secrets (they contain resource attributes).
- **Plan/apply review gates:** `plan` is the review artifact, not the code diff. For prod-impacting applies, require (1) plan reviewed by a second person, (2) apply from CI only (no laptop applies — laptop state = drift), (3) destroy operations require a different, stronger gate than creates.
- **Blast-radius partitioning:** separate state per environment; separate state per failure domain within prod (per region/cluster). Rule of thumb: no single `apply` should be able to touch more than one region or more than ~25% of a service tier. If an apply *could* delete the database, the state layout is wrong regardless of who reviews it.

Heuristics with numbers:

- Plan output > ~500 resource changes on an intended-small change = state layout or module coupling smell. Investigate before applying.
- Any resource guarded by `prevent_destroy` deserves a written runbook for the day it must be destroyed.
- Treat provider upgrades like dependency upgrades: scheduled, one provider at a time, never bundled with feature changes.

## Deploy Strategies

| Strategy | Mechanism | Choose when | Reject when | Rollback story |
|---|---|---|---|---|
| Rolling (in-place) | Replace pods/instances N at a time | Stateless services, no strict version-coexistence needs | Long DB migrations read by both versions; need instant revert | Roll-forward or rolling redeploy (minutes) |
| Blue-green | Two full stacks, flip traffic | Need instant (<1 min) revert; expensive-but-rare releases | Cost of 2x capacity matters; stateful coupling between stacks | Flip traffic back |
| Canary | Route small % to new version, analyze, ramp | High traffic (statistics work), strong SLO telemetry exists | Traffic too low for signal (<~1k req/min per stage), no per-version metrics | Cut % back to 0 |
| Shadow / dark launch | Mirror traffic, no user-visible response | Rewrites of hot paths; validating capacity | Side effects duplicated (double emails/charges) | None needed — never live |
| Feature-flag rollout | Deploy code dark, ramp users via flag | Any user-facing change; independent of deploy cadence | Flags cannot mask schema/data changes | Flag off (< seconds) |

Opinions:

- **Default is rolling + flags.** Add canary when traffic and telemetry support statistical decisions. Add blue-green only when revert-time requirements beat the capacity cost.
- **Schema changes are the real constraint, not compute.** Design deploys around the "expand → migrate → contract" (parallel change) pattern: never deploy code that reads a column in the same change that drops it. One-contract-per-deploy: each deploy leaves the system compatible with the previous version *and* the next.
- Canary % ladder that works in practice: 1% (5–10 min) → 5% → 25% → 50% → 100%, with automated abort on SLO burn at every rung. Do not start canaries below ~1% unless traffic is enormous — the signal is noise.
- **Automated rollback triggers, decided in advance:** error-rate > 2x baseline sustained 5 min; p99 latency > 1.5x baseline sustained 10 min; saturation (CPU/memory) > 90% on the new version. Write them into the rollout config. "A human will decide" at 3am means nobody rolls back for an hour.

Deploy gates tied to SLOs:

- If the service's error budget is exhausted, the release gate tightens: canaries mandatory, ramp windows lengthen, or releases freeze for that service. Encode the policy in the pipeline, not in a meeting.
- Gate on *burn rate*, not raw error rate — raw rates make every service fail at different thresholds and teach teams to override gates.

## Feature Flags

Taxonomy — the type determines lifetime and governance:

| Type | Purpose | Max lifetime | Governance |
|---|---|---|---|
| Release flag | Hide unfinished work; decouple deploy from release | ≤ 60 days, then delete | Team-owned; kill-date in the flag name/config |
| Experiment flag | A/B measurement | Duration of experiment + 2 weeks cleanup | Needs a stated metric and sample-size estimate before enabling |
| Ops flag | Runtime kill-switch / load shed / degrade | Permanent, but few (< 20 per service) | Owned by on-call; tested quarterly (a kill-switch that's never been thrown fails when thrown) |
| Permission flag | Entitlement/plan gating (early access, premium tiers) | Long-lived by design | Product-owned; lives in config-as-data, not sprinkled conditionals |

Rules:

- **Every release flag gets a kill-date at creation** and a cleanup ticket. Flag debt is a real liability class: dead branches never tested, config matrix explosion, and the eventual "which of these 300 flags are load-bearing?" archaeology. Measure flags per service; > ~50 active flags in one service means cleanup is overdue.
- **Percentage rollout math:** ramp by *stable bucketing* (hash user/session ID, not random per request) so a user's experience doesn't flicker. Beware bucket-count interactions: flag % × experiment variant × regional config = config matrix that must be tested on the diagonal.
- Flags do not excuse tests. The flag-off path AND flag-on path both get tested; an untestable flag combination is a bug in the flag design.
- Long-lived permission flags belong in evaluation at auth time (one decision point), not re-evaluated ad hoc at each call site.

## Environment Strategy

- **Three environments is the sweet spot** for most orgs: dev (per-developer or ephemeral per-PR), staging (prod-shaped, shared), production. Two is too few (no integration rehearsal); five+ usually means "envs as blame shields" — each extra env adds config skew and deployment lag to every release.
- **Ephemeral PR environments** beat shared dev environments once the app is containerized: no queueing, no "who broke dev", automatic teardown. The cost is seed-data and dependency management — solve it once, centrally.
- **Parity requirements, in descending priority:** (1) same deploy mechanism as prod (the pipeline must be the *only* path), (2) same topology shape (a mini version of the real dependency graph), (3) same config mechanism, (4) scaled-down data volume. Never "same" data — masked/synthetic subsets only. Parity of *mechanism* matters more than parity of *size*.
- **Config management:** one config format, one resolution order (defaults → environment → secret store → feature flags), and the ability to dump the effective resolved config per environment (redacted) for debugging. Config skew between staging and prod is the top cause of "worked in staging" incidents — make diffs of effective config easy and routine.
- Secrets never differ by mechanism across envs — only by value. If staging reads secrets from a file and prod from a secret manager, staging is testing the wrong system.

## SRE Foundations

**Error budget policy.** SLO defines the budget; policy defines what the budget buys. Example policy table:

| Budget remaining | Release posture | On-call posture |
|---|---|---|
| > 50% | Normal cadence | Normal; fund reliability work opportunistically |
| 25–50% | Canary required, longer soaks | 25% of eng time on reliability items |
| < 25% | Rollouts gated on review; freeze non-essential changes | 50% of eng time on reliability |
| Exhausted | Feature freeze for the service; only fixes and reliability work ship | All-hands on the top reliability defect |

**Toil.** Measure it: manual, repetitive, automatable, tactical work. Rule of thumb — toil above ~30% of an on-call/engineering week is a staffing bug, and the response is an automation project with a name and an owner, not endurance. Track toil per quarter like you track uptime.

**On-call design:**

- Rotate weekly (or biweekly); never sole-on-call for critical systems without a documented secondary.
- Every page must be actionable, linked to a runbook, and have a defined severity. Pages that recur without action get deleted or fixed — a noisy pager trains humans to ignore pages, which is the actual outage.
- Max ~2 pages/shift target; more means alerting is broken, not that the on-call is weak.
- Compensation and post-incident time-off are policy, not favors. Uncompensated on-call decays into no-on-call.

**Incident severity taxonomy** (define once, drill it):

| Sev | Definition | Response |
|---|---|---|
| Sev1 | Customer-facing outage or data loss in progress | Page immediately; incident commander declared; exec + comms notified; status page |
| Sev2 | Major degradation, SLO burning fast, workaround exists | Page during business hours; IC assigned; status page if visible |
| Sev3 | Minor degradation, budget burning slowly | Ticket + business-hours response |
| Sev4 | Latent risk found (no user impact) | Ticket; scheduled remediation |

**Blameless postmortem template** (one page, within 48h for Sev1/2):

1. **Impact** — duration, users affected, revenue/SLO cost, in numbers.
2. **Timeline** — detection → mitigation → resolution, with times; detection lag is a first-class finding.
3. **Root cause(s)** — technical *and* systemic (why did the guardrails not catch it?). "Human error" is never a root cause; the error is in the system that allowed the human error to reach production.
4. **What went well** — preserve it.
5. **Action items** — each with owner, ticket, due date, and a bias toward *structural* fixes (delete the failure class) over process fixes ("be more careful"). Cap at ~5; more means the incident found too much and the top items need priority triage, not a longer list.
6. **Review** — action items from the last N postmortems get re-audited quarterly; unshipped action items are the leading indicator of the repeat incident.

## Failure-Class Taxonomy

Delivery-system failures cluster; diagnose by class, not by instance:

| Class | Signature | Structural fix |
|---|---|---|
| **Flag debt** | "Works in prod but I don't know which flag combination"; dead code paths; untested branches | Kill-dates, flag count budget, quarterly flag audit |
| **Drift** | Pipeline green, prod diverges; hand-fixes during incidents; "we don't dare re-apply" | Continuous drift detection, exclusive state ownership, no laptop applies |
| **Config skew** | Worked in staging, fails in prod; env-specific behavior nobody wrote down | Single config mechanism, effective-config dump + diff, parity of mechanism |
| **Gate theater** | Gates that never fail; approvals that nobody reads; CI passing while prod burns | Delete non-failing gates; move judgment to runtime admission with SLO signals |
| **Big-bang release** | Weekly/monthly batch deploys; rollback = roll back everything | Smaller batches via flags; the deploy cadence is the smallest unit of risk |
| **Schema/deploy coupling** | Deploys fail on migration steps; old and new versions incompatible | Parallel-change (expand/contract) discipline; one contract per deploy |
| **Alert fatigue** | Pager fires, nothing is done, page ignored during the real outage | Actionability audit, page budget (≤2/shift), delete or fix non-actionable alerts |

## Anti-Patterns

- **Staging as the primary QA strategy.** Staging catches integration typos; production problems are load, data shape, and config — caught by observability and progressive delivery, not by a week of manual staging passes.
- **Hand-edited production state** ("quick console fix") without a same-day code/state commit. This is how drift and "we don't know why prod differs" begin.
- **Change freeze as the reliability strategy.** Freezes defer risk into a lump that ships at once after the freeze. Error budgets beat freezes: they price risk continuously instead of banning it periodically.
- **One giant Terraform state / one pipeline for everything.** Any single point through which all change must funnel becomes the org's bottleneck and its single blast radius.
- **Rollback that has never been rehearsed.** A rollback path untested in the last quarter is a rumor. Drill it (staging or game-day) before trusting it.
- **MTTR theater** — optimizing "time to close the ticket" while time-to-detect and time-to-mitigate worsen. Measure the full timeline.
- **"We'll add observability after launch."** Without per-version metrics there is no canary, no budget policy, no rollback trigger — delivery safety *is* telemetry. Telemetry design detail: see [telemetry.md](telemetry.md).

## Cross-References

- Pipeline speed, caching, and smoke-tier mechanics → **devops-engineer**
- In-cluster rollout mechanics, manifests, GitOps runtime → **kubernetes-engineer**
- SLO/metric design and tracing → [telemetry.md](telemetry.md) in this skill
- Capacity, consistency, and scale-shape decisions that constrain deploy topology → [scale.md](scale.md)
- Threat-driven review of the delivery path itself (supply chain, pipeline as attack surface) → [threat-modeling.md](threat-modeling.md) and **threat-modeler**
