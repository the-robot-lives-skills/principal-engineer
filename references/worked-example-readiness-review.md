# Worked Example — Readiness Review

*Load when: preparing a real service for its first production traffic, when you want the readiness method applied end-to-end, or when you need a model for negotiating gate failures and launch waivers with a service owner.*

## Scenario

An internal service — the **billing reconciliation worker** (`recon-worker`) — is being prepped for first real production traffic. It consumes a nightly queue of payment-processor settlement files, reconciles them against internal ledger entries, writes mismatch records, and triggers refunds for confirmed double-charges. Until now it has run in shadow mode (read everything, write nothing) against production data. The team wants to flip it to "live" — actually executing refunds.

This walkthrough demonstrates the service-readiness review: scope → checklist by domain → failure drill → launch decision. It references `assets/readiness-review-checklist.md` and uses its seven domains: Reliability, Operability, Capacity, Observability, Security, Data Safety, Failure Drills.

## Step 1 — Scope the Review

Two scoping decisions shape everything downstream:

**Traffic model.** Not request-driven — this is a batch service with a daily window and a hard business deadline: settlement files arrive ~02:00 UTC, refunds must be executed before the processor's cutoff (~12:00 UTC). The readiness questions are therefore *throughput and completion-by-deadline* questions, not p99-latency questions. A readiness review that naively applies a request-service template to a batch service asks the wrong gates (latency SLOs) and skips the right ones (replay, deadline-miss behavior, idempotent re-execution).

**Data classification.** The service reads payment-processor settlement data and internal ledger records, and it *executes money movement*. That puts it at **tier-2 controls**: encrypted at rest and in transit, least-privilege access to the ledger DB, audit trail for every refund decision, no PII in logs, and change management on anything touching the refund path. Tier-2 doesn't mean "bank grade" — it means the control set is enumerated and *evidenced*, and the review's job is to check evidence, not vibes.

Explicitly out of scope for this review (owned elsewhere): the payment processor's own reliability; the ledger DB's failover (covered by the data platform's readiness review); fraud-rule correctness (a separate model review — here we only require that the fraud gate is *called*, not that it's right).

## Step 2 — Checklist by Domain

The full checklist lives in `assets/readiness-review-checklist.md`. Below: the representative items, with the evidence standard applied. Three PASS, two FAIL — the failures and their negotiated remediations are where the review earns its keep.

### Passing items (evidence shown, not asserted)

| Item | Domain | Evidence |
|---|---|---|
| **Idempotent refund execution** — replaying a settlement file must not double-refund | Reliability | Refund inserts carry a deterministic key (processor-txn-id + file-batch-id); a shadow-mode rehearsal replayed the same file 3×, ledger showed exactly one refund per mismatch. Enforced by a unique index, not application logic — the DB is the last line, not the worker. |
| **Least-privilege access** | Security | Worker's DB role can INSERT refunds and UPDATE reconciliation status; cannot SELECT cardholder columns (tokenized refs only), cannot DELETE. Verified by running the actual grant set through a canary query suite in staging — not by reading the migration file. |
| **Completion-by-deadline at 2× current volume** | Capacity | Load rehearsal with doubled synthetic file size: full reconciliation 47 min against a 10-hour budget. The bottleneck is processor API rate for refunds, measured at 8% of their documented limit. Headroom is real, not assumed. |
| **Audit trail for every refund** | Security (tier-2) | Every refund row links to the mismatch record, the source file SHA, and the rule version that flagged it. Spot-check: 10 random refunds from shadow mode traced end-to-end in under 5 min each. |

The pattern in the passing evidence: each item was verified by *exercising* the control, not by confirming it exists. The unique-index check replayed a file; the access check ran canary queries. "We have a unique constraint in the migration" is a claim; the replay is evidence.

### Failing items and the negotiated remediation

**FAIL 1 — Restore-from-backup never tested (Data Safety).** The ledger-side and the worker's own state DB both have backups configured — and neither has ever been restored anywhere. For a service whose entire failure mode is "the data is wrong," an untested backup is a hope, not a control.

*Negotiated remediation:* a scheduled restore drill **before GA** — restore the worker's state DB from last night's backup into an isolated environment, run a full reconciliation against it, and diff the mismatch output against the primary's. Owner: the service team's on-call lead. Scheduled: within 10 business days; live gate — this blocks *full* traffic, not the limited tier.

*Why drill-before-GA rather than blocking entirely:* the limited launch tier (below) processes one storefront's files, and refunds there are capped at $500/txn. The restore drill protects against catastrophic state loss; the limited tier bounds the blast radius enough that the drill can run in parallel with first traffic. That's a judgment call, and it's written down as such — see the waiver list.

**FAIL 2 — No runbook for the replay path (Operability).** The team knows the refund path has a replay mode (`--replay-file`), but there is no written procedure for the scenario that actually requires it: the 11:00 UTC page that says "reconciliation failed at file 3 of 7, deadline is 12:00." Who decides to replay? What happens to files 1–2 (already processed — the idempotency key makes replay safe, but the on-call engineer doesn't know that at 11:05)? What's the abort criterion — when do you *not* replay and escalate to manual reconciliation instead?

*Negotiated remediation:* runbook written and **exercised in the game-day** (Step 3) before limited launch. Contents: decision tree (auto-retry vs. replay vs. manual), the idempotency guarantee stated in one paragraph with the exact key definition, abort criteria (2 failed replay attempts, or mismatch rate > 5% in any file → halt + page ledger team), and the manual-reconciliation fallback contact. Owner: service tech lead.

The distinction that matters here: a runbook that has never been *executed* under pressure is documentation, not capability. Binding it to the drill is what upgrades it.

### Waived item (recorded honestly)

**WAIVED — Multi-region deployment (Reliability).** The service is single-region. Formal standard for tier-2 says region-loss RTO of 24h. Reality: if the region is gone, the *processor's* systems are also degraded, settlement files aren't arriving, and refunds have a multi-day natural grace period before customer impact. Cost of multi-region: significant, for near-zero risk reduction.

*Waiver terms:* waived by the platform principal (the reviewer's own org), named owner: service tech lead, **expiry: 90 days** — re-evaluated when the service takes on same-day refund SLAs or second processor integration, either of which changes the blast-radius math. A waiver without an expiry is just a decision someone else has to relitigate blind.

## Step 3 — The Failure Drill (Game-Day)

One drill, chosen for maximum learning per unit of setup: **kill the ledger DB dependency mid-run.**

Setup: staging environment, production-shaped data volume, the drill conductor (not the operator) injects a 6-minute ledger DB outage starting mid-reconciliation. Stated objective: the service reaches a *defined* degraded mode, and the operator follows the (new) runbook to a clean recovery.

**What was expected:** worker pauses reconciliation, buffers in-flight file state, resumes when the DB returns.

**What actually happened — three findings:**

| # | Finding | Severity | Root cause |
|---|---|---|---|
| 1 | Worker surfaced *success* on the dashboard while silently dead-lettering every file it had in flight | **High** | The queue consumer caught the connection error, dead-lettered the message, and acked — the metric that "files processed" counted acks, not completions. Green dashboard during an outage. |
| 2 | Dead-lettered files were never reprocessed — no consumer scanned the DLQ | **High** | The DLQ existed as infrastructure; nothing read it. Three files would have silently skipped reconciliation *forever* — exactly the class of silent failure this service exists to prevent. |
| 3 | On resume after DB recovery, 2 mismatch records were written with NULL `rule_version` | **Medium** | The reconnect path populated a fresh worker context that lost the rule-version field; validation only checked non-null on the interactive path, not the batch insert. |

Finding 1 is the one to sit with: the drill's stated purpose was "does it degrade gracefully," and the answer was *worse than not degrading* — it degraded while reporting health. Every finding was fixed and re-drilled (second run clean: pause, buffer, resume, zero DLQ accumulation, dashboard honestly red then green). The runbook written for FAIL 2 was the document the operator actually followed in run two — and its abort criteria were exercised when the first replay attempt (of the injected failure) tripped the "2 failed attempts" rule correctly.

This is why drills precede launch rather than follow it: findings 1 and 2 in production, unobserved, would have surfaced months later as "why did these 3 settlement files never reconcile?" — an archaeology project instead of a Tuesday.

## Step 4 — Launch Decision

**Decision: conditional GO, limited tier.** The gate summary:

| Gate | Status | Condition attached |
|---|---|---|
| Reliability (idempotency, replay safety) | PASS | — |
| Security (tier-2 access, audit trail) | PASS | — |
| Capacity (2× headroom, deadline margin) | PASS | — |
| Reliability (multi-region resilience) | **WAIVED** | 90-day expiry, named re-eval trigger |
| Operability (replay runbook) | **FAIL → closed** | Runbook written + exercised in game-day |
| Observability (honest health signal) | **FAIL → closed** | Finding 1 fix landed: "files processed" counts completions, not acks |
| Data Safety (restore drill) | **FAIL** | Drill before GA; limited tier proceeds |
| Failure Drills (game-day) | **FAIL → closed** | DLQ consumer landed, re-drill clean |

**Launch tier:** limited — one storefront's settlement files (≈5% of volume), refund cap $500/txn, two weeks minimum before GA consideration. This is not arbitrary caution: the limited tier is sized so that *total* financial exposure under worst-case simultaneous failure of every open finding is below the manual-reversal team's routine daily capacity. The tier is the compensating control for the open gate.

**Escalation criteria (written before launch, not improvised during):**

| Trigger | Action |
|---|---|
| Any duplicate refund detected (idempotency violation — the unique index firing on insert) | Halt refunds immediately, page service lead + ledger team; this is a control failure, not a bug |
| Mismatch rate > 5% in any single file | Halt, manual reconciliation for that file; investigate before resume |
| Deadline miss (reconciliation incomplete at 11:00 UTC) | Runbook decision tree: replay → escalate path |
| DLQ depth > 0 for 24h | Ticket + on-call review; persistent DLQ accumulation is the drill's finding 1 recurring |
| Dashboard/health signal disagrees with any manual check | Trust the manual check; treat the signal as down (finding 1's lesson, operationalized) |

**GA criteria:** restore drill complete and diff-clean; two consecutive clean weeks at limited tier; DLQ consumer alerting live; waiver review or renewal.

## What This Example Teaches

| Principle | Where it showed up |
|---|---|
| Evidence, not claims | Every PASS was demonstrated by exercising the control (replay rehearsal, canary grants, load rehearsal), not by reading configs |
| Scope the review to the service's actual shape | Batch + deadline service got capacity/deadline/replay gates, not p99 gates |
| Tier the controls to the data | Tier-2 enumeration made the security gate checkable instead of atmospheric |
| Negotiate failures into owned, dated remediations | Both FAILs became named-owner actions; blocking versus conditional was argued from blast radius, not discomfort |
| Waivers have owners and expiries | Multi-region waiver is a recorded decision with a re-evaluation trigger, not a shrug |
| Drills find what checklists can't | The checklist passed resilience-theoretically; the drill found the green-dashboard lie and the orphaned DLQ |
| The launch tier is a control | Limited tier sizes the worst-case exposure so open findings can't cause unbounded harm |
| Escalation criteria are pre-committed | Written before launch, including "trust the manual check over the dashboard" — decisions made under pressure should be made in advance |
