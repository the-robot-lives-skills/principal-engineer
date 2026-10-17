---
name: principal-engineer
description: >-
  Senior IC judgment across the full system lifecycle: performance regressions,
  scale and distributed-systems design, production readiness reviews, threat
  modeling triage, telemetry/SLO design, delivery architecture, code review
  bars, and the hardware-level reasoning behind latency numbers. Use when a
  task needs architecture-level decisions, go/no-go judgment, or deep
  cross-domain debugging — not just code authoring.
extended_description: >
  Principal-level engineering knowledge base: the judgment layer above
  single-domain skills. Use this skill when the user needs to diagnose a p99
  latency regression, design for scale (sharding, queues, idempotency,
  backpressure, consistency), run or adjudicate a production readiness review,
  design telemetry/SLOs/dashboards, make delivery-architecture decisions
  (deploy tiers, feature flags, IaC review), set code review and API design
  bars, scope or triage an authorized penetration test, or reason about the
  hardware-software interface (cache lines, NUMA, syscalls, JIT) behind a
  performance number. Also trigger on "design review", "is this service ready
  for production", "why is this slow", "should we shard", "pentest report came
  back", "threat model this design", or "what would a principal engineer do".
  For pipeline speed mechanics, k8s runtime ops, full threat-model frameworks,
  or refactor mechanics, this skill routes to devops-engineer,
  kubernetes-engineer, threat-modeler, and refactoring-engineer respectively.
ch-description: >-
  資深工程師判斷力：涵蓋效能回歸診斷、規模與分散式系統設計、生產就緒審查、
  威脅建模、遙測與 SLO 設計、交付架構、程式碼審查標準與硬體層推理。
  適用於需要架構層決策、上線判斷或跨領域深度除錯的任務。
---

# Principal Engineer

Judgment-layer knowledge base for senior IC work. Each reference is a self-contained, opinionated playbook that loads only when the task calls for it.

## Core Philosophy

1. **Measure, then judge.** Every claim about a system is backed by evidence — a metric, a trace, a drill — never vibes. Belief is not evidence.
2. **Invariants before interfaces.** Name what must always be true before designing how. Most bugs are invariant violations nobody wrote down.
3. **Gate the blast radius, not the speed.** Fast ships and safe ships are the same discipline: tiered tests, progressive delivery, explicit rollback.
4. **Design for the failure you can name.** Enumerated failure classes with structural fixes beat generic "best practices".
5. **Defer scale until numbers demand it — then know exactly which lever.** The scale-later decision table is as much a skill as the sharding strategy.

## When to Use This Skill

- **p99 latency regression** — diagnosing and closing the loop on tail-latency regressions
- **Scale design decisions** — sharding, queues, idempotency, backpressure, consistency tradeoffs
- **Production readiness review** — go/no-go adjudication, runbook audits, failure drills
- **Telemetry design** — SLOs, burn-rate alerting, sampling, cardinality budgets
- **Delivery architecture** — deploy tiering, feature-flag rollouts, IaC review, environment strategy
- **Code quality bars** — API design judgment, review standards, refactor-vs-rewrite calls
- **Security judgment** — threat-model scoping, pentest report triage, authorized-test methodology
- **Low-level reasoning** — interpreting cache/NUMA/syscall/JIT effects behind a latency number

## Anti-Scope

- **CI speed mechanics** (parallel builds, layer caching, smoke tiers) → `devops-engineer`
- **Kubernetes runtime operations** → `kubernetes-engineer`
- **Full threat-model frameworks & compliance mapping** → `threat-modeler`
- **Refactor mechanics** (shims, strangler, parallel migration) → `refactoring-engineer`
- **Full SDLC loop orchestration** → `sdlc-engineer`
- **Agent/MCP/server authoring** → `agent-architect`, `mcp-engineer`

## Domain Router

Load at most 2 sections per invocation unless the task genuinely spans them.

| Task / Symptom | Load |
|---|---|
| p99 latency regression, "why is this slow", profiling | `references/performance.md` (+ `references/telemetry.md` if signals are missing) |
| Flame graph, GC pressure, per-language perf gotchas | `references/performance.md` |
| Sharding, queues, idempotency, backpressure, consistency | `references/scale.md` |
| SLOs, alerting, dashboards, sampling, cardinality | `references/telemetry.md` |
| Deploy strategy, feature flags, IaC review, on-call design | `references/devops.md` |
| Launch review, go/no-go, runbooks, failure drills | `references/service-readiness.md` (+ `assets/readiness-review-checklist.md`) |
| Threat model scoping, abuse cases, risk ranking | `references/threat-modeling.md` |
| Pentest report triage, authorized-test scoping | `references/penetration-testing.md` |
| API design, review bars, refactor-vs-rewrite, tech debt | `references/elite-code.md` |
| Latency numbers don't add up; cache/NUMA/syscall/JIT questions | `references/hardware.md` |
| Full walkthrough of the perf method | `references/worked-example-perf-regression.md` |
| Full walkthrough of a readiness review | `references/worked-example-readiness-review.md` |

## Quick Start

1. **Diagnose a regression**: `references/performance.md` → method §1-3; if instrumentation is missing, `references/telemetry.md` first.
2. **Adjudicate a launch**: `references/service-readiness.md` + fill `assets/readiness-review-checklist.md`; escalate security gate to `threat-modeler`.
3. **Design for load**: `references/scale.md`; when it ships, `references/devops.md` for the rollout path.
4. **See it done end-to-end**: the two worked examples.

## Bundled Resources

### Root
- [INTRODUCTION.md](references/INTRODUCTION.md) — consumer I/O contract (read first)

### References (`references/`)
- [agent-playbook.claude-code.md](references/agent-playbook.claude-code.md) — agent role + execution workflows
- [performance.md](references/performance.md) — profiling method, bottleneck taxonomy, per-language gotchas
- [scale.md](references/scale.md) — sharding, queues, idempotency, backpressure, consistency
- [telemetry.md](references/telemetry.md) — metrics/traces/logs, SLOs, burn-rate alerting, OTel
- [devops.md](references/devops.md) — delivery architecture, IaC, deploy tiers, feature flags, SRE basics
- [service-readiness.md](references/service-readiness.md) — readiness review method, launch gates, drills
- [threat-modeling.md](references/threat-modeling.md) — when to model, trust boundaries, risk ranking
- [penetration-testing.md](references/penetration-testing.md) — authorized-test methodology, report triage
- [elite-code.md](references/elite-code.md) — invariants, API design, review bars, debt portfolio
- [hardware.md](references/hardware.md) — memory hierarchy, NUMA, syscalls, ELF/JIT, eBPF
- [worked-example-perf-regression.md](references/worked-example-perf-regression.md) — p99 regression end-to-end
- [worked-example-readiness-review.md](references/worked-example-readiness-review.md) — launch review end-to-end

### Assets (`assets/`)
- [project-tracker.md](assets/project-tracker.md) — progress tracker for review/remediation work
- [readiness-review-checklist.md](assets/readiness-review-checklist.md) — fillable go/no-go checklist

### Scripts (`scripts/`)
- Reserved for future automation (empty).

## Related Skills

> For CI/CD speed mechanics — parallel builds, Docker layer caching, smoke-tier gating, git-driven releases — see **devops-engineer**.
> For Kubernetes manifests, charts, and in-cluster debugging, see **kubernetes-engineer**.
> For full STRIDE/PASTA assessments, OWASP audits, and compliance mapping, see **threat-modeler**.
> For refactor execution — interface-first decomposition, shims, strangler migrations — see **refactoring-engineer**.
> For full SDLC loop orchestration across personas/stories/release, see **sdlc-engineer**.
> For API contract design deliverables (OpenAPI specs, versioning policy), see **api-designer**.

**Trigger boundary:** this skill owns the *judgment layer* — deciding what matters, ranking risks, adjudicating readiness. When the task is executing mechanics inside one of the domains above, route to the owning skill instead.

- **devops-engineer** — CI/CD speed mechanics: parallel builds, layer caching, smoke tiers, git-driven releases
- **kubernetes-engineer** — Kubernetes manifests, charts, and in-cluster runtime operations
- **threat-modeler** — full STRIDE/PASTA assessments, OWASP audits, compliance mapping, k8s hardening
- **refactoring-engineer** — refactor execution: interface-first decomposition, shims, strangler migrations
- **sdlc-engineer** — full SDLC loop orchestration across personas, stories, release, and feedback
- **api-designer** — API contract deliverables: OpenAPI specs, versioning policy, contract evolution
