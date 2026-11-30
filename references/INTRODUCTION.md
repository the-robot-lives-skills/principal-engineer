---
skill: principal-engineer
version: "1.0"
compatible_with:
  - claude-code
last_updated: 2026-09-01
---

# Principal Engineer — Introduction

Judgment-layer knowledge base for senior IC work: performance diagnosis, scale design, production readiness adjudication, telemetry architecture, delivery decisions, code-quality bars, security judgment, and hardware-level reasoning. Each reference is a self-contained, opinionated playbook; the SKILL.md router table maps symptoms to at most 2 sections per invocation.

## Input Contract

```yaml
inputs:
  arguments:
    - name: task_description
      type: freeform
      required: true
      description: "The judgment call or diagnosis needed"
      example: "checkout API p99 went from 180ms to 900ms over two weeks — find it"

    - name: evidence
      type: file-path | freeform
      required: false
      description: "Metrics, traces, flame graphs, dashboards, pentest reports, designs, or checklists to adjudicate"
      example: "grafana screenshot + a trace from the slow tail"

    - name: scope
      type: choice
      required: false
      description: "diagnose | design | review | triage (auto-detected from task if omitted)"
      example: "review"

  file_conventions:
    - pattern: "assets/readiness-review-checklist.md"
      format: markdown
      description: "Fillable go/no-go checklist consumed by readiness reviews"
      schema: "Checkbox claims per domain, each requiring an evidence link; Go/No-Go summary table"

    - pattern: "assets/project-tracker.md"
      format: markdown
      description: "Progress tracker for multi-day remediation or review work"
      schema: "Workstream table with status, owner, evidence"

  context_expectations:
    - "Some access to system evidence: metrics/traces/logs, deploy history, or design docs"
    - "No assumptions about stack; per-language sections cover BEAM/Go/JVM/Node/Python/Rust"
```

## Output Contract

```yaml
outputs:
  artifacts:
    - name: diagnosis
      trigger: "performance / regression / reliability tasks"
      format: markdown
      contains: "Framing vs SLO, evidence table, ranked hypotheses with signatures, root cause, fix, guardrail"

    - name: design-review
      trigger: "scale / API / delivery design questions"
      format: markdown
      contains: "Decision table applied to the case, chosen option with tradeoffs, explicit not-chosen list, anti-pattern risks"

    - name: readiness-verdict
      trigger: "launch reviews"
      format: markdown
      contains: "Filled checklist, gate table (PASS/FAIL/WAIVED with owner + expiry), launch tier, escalation criteria"

    - name: triage-report
      trigger: "pentest report / threat model triage"
      format: markdown
      contains: "Calibrated severities, false positives called out, remediation owners, retest plan"

  conventions:
    - "Every claim cites evidence: a metric, a trace, a drill result, or a named test"
    - "Recommendations carry numbers (targets, budgets, thresholds), not adjectives"
    - "Waivers are explicit: named owner, expiry date, compensating control"
    - "No exploit payloads or bypass techniques — ever"

  handoffs:
    - "CI speed mechanics → devops-engineer"
    - "k8s runtime ops → kubernetes-engineer"
    - "Full threat-model framework / compliance → threat-modeler"
    - "Refactor mechanics → refactoring-engineer"
```

## Conventions

- **Router discipline**: read the SKILL.md table, load ≤2 reference files, work the task. References are self-contained — no required reading order.
- **Evidence-first**: if a requested verdict lacks evidence, the output says what evidence is missing and the cheapest way to get it — it does not guess.
- **Opinionated defaults**: sections take positions. Where the position may not fit, the tradeoff is stated so it can be argued with.

## Reading Order

1. `../SKILL.md` — router table (always first)
2. The 1–2 referenced section files the router selects
3. `../assets/readiness-review-checklist.md` when adjudicating a launch
4. Worked examples when learning the method, not during the fire
