# Readiness Review — Go/No-Go Checklist

Evidence-based readiness review — every item needs evidence, not belief. Link the artifact (test log, dashboard, drill record) next to each checked item. An item checked without evidence is unchecked.

**Service:** _______________ **Review date:** ___________ **Reviewer:** ___________ **Requested tier:** internal beta / limited / GA

---

## 1. Reliability

- [ ] Failure modes enumerated for every external dependency; user-visible behavior documented per failure (evidence: __________)
- [ ] Fault tree answers all four questions per dependency: slow / down / garbage / recovery-while-degraded (evidence: __________)
- [ ] Graceful degradation modes defined and triggered automatically (read-only, cached, feature-off) (evidence: __________)
- [ ] Timeouts with jitter + capped retries on every external call; retry storm impossible (evidence: __________)
- [ ] Circuit breakers on risky dependencies; thresholds and open-state behavior stated (evidence: __________)
- [ ] Restart safety: kill any instance under load — no data loss, no stuck locks (evidence: __________)
- [ ] SPOFs listed and eliminated or accepted in writing (evidence: __________)

## 2. Operability

- [ ] Runbook exists for every paging alert: meaning, confirmation, mitigation, escalation (evidence: __________)
- [ ] Top 3 runbooks rehearsed within the last release cycle, dates recorded (evidence: __________)
- [ ] Full deploy executed end-to-end in staging including config/secrets (evidence: __________)
- [ ] Rollback executed in staging, < 10 min, timed (evidence: __________)
- [ ] Migration rollback story tested or forward-fix plan written (evidence: __________)
- [ ] All config externalized; no manual secret-paste steps at launch (evidence: __________)
- [ ] On-call has documented prod access + audited break-glass path (evidence: __________)

## 3. Capacity

- [ ] Expected peak stated with source (RPS / concurrency / queue depth / growth) (evidence: __________)
- [ ] Load test at ~1.4x peak: p50/p95/p99 and error rate recorded (evidence: __________)
- [ ] Utilization at peak within policy: CPU < 60%, DB pool < 70%, queues bounded (evidence: __________)
- [ ] Scaling triggers + ceilings defined (max replicas, DB limits, rate limits) (evidence: __________)
- [ ] Team can name the first bottleneck at 2x load (evidence: __________)
- [ ] Cost estimated at 1x and 10x traffic (evidence: __________)

## 4. Observability

- [ ] Golden-signal dashboard wired: latency, traffic, errors, saturation (evidence: __________)
- [ ] Every paging alert test-fired and links to its runbook (evidence: __________)
- [ ] Every user-visible failure mode from the fault tree is detected by something (evidence: __________)
- [ ] Trace IDs propagate across service boundaries (evidence: __________)
- [ ] On-call opened the dashboard during a drill, not just received the link (evidence: __________)

## 5. Security

- [ ] Threat model exists; trust boundaries drawn; top threats dispositioned (evidence: __________)
- [ ] AuthN/AuthZ on every non-public endpoint, enforced server-side (evidence: __________)
- [ ] No secrets in code/logs/images; rotation path documented (evidence: __________)
- [ ] Input validated at every trust boundary incl. webhooks and uploads (evidence: __________)
- [ ] No known-critical CVEs in shipped dependencies; CI scanning wired (evidence: __________)
- [ ] PII/financial data classified; retention defined (evidence: __________)

## 6. Data Safety

- [ ] Restore executed into a clean environment; RTO measured: ______ (evidence: __________)
- [ ] RPO stated, matches business tolerance, backup schedule delivers it (evidence: __________)
- [ ] Point-in-time recovery enabled and tested on the primary datastore (evidence: __________)
- [ ] Destructive operations have soft-delete/trash window or are audited (evidence: __________)
- [ ] Cross-region/AZ exposure is a documented decision, not an accident (evidence: __________)

## 7. Failure Drills

- [ ] Chaos scenarios ranked by likelihood x blast radius; top-3 list attached (evidence: __________)
- [ ] Top 3 scenarios drilled in staging (dependency outage, instance kill, datastore failover) (evidence: __________)
- [ ] Every risky capability has a tested kill-switch (flag/config/disable) (evidence: __________)
- [ ] Degraded-mode drill matched documented graceful degradation (evidence: __________)
- [ ] Synthetic alert drill: time-to-page, time-to-cause, time-to-mitigation measured (evidence: __________)
- [ ] Post-launch game day scheduled (evidence: __________)

---

## Severity Summary

Count P0 / P1 failures per domain. A P0 without a compensating control = NO-GO.

## Go/No-Go Summary

| Domain | Gate | Waiver owner | Waiver deadline | Compensating control | Evidence |
|--------|------|--------------|-----------------|----------------------|----------|
| Reliability | PASS / FAIL / WAIVED | | | | |
| Operability | PASS / FAIL / WAIVED | | | | |
| Capacity | PASS / FAIL / WAIVED | | | | |
| Observability | PASS / FAIL / WAIVED | | | | |
| Security | PASS / FAIL / WAIVED | | | | |
| Data Safety | PASS / FAIL / WAIVED | | | | |
| Failure Drills | PASS / FAIL / WAIVED | | | | |

**Verdict:** GO / CONDITIONAL GO (tier capped to: ______) / NO-GO

**Conditions & deadlines:** _______________________________________________

**Reviewer signature / date:** _____________________________________________

## Day-2 Obligations (agreed at review)

- [ ] On-call handoff complete before GA (evidence: __________)
- [ ] Daily dashboard review during first 2 weeks, owner: __________
- [ ] Cost review at 2 weeks, owner: __________
- [ ] P2 findings ticketed with owners by: __________
- [ ] First game day within 30 days, owner: __________
- [ ] Deprovision plan documented (evidence: __________)
