# Threat Modeling

*Load when: security review of a design, a new auth flow or external integration is being added, deciding where trust boundaries go, writing abuse cases for a feature, ranking or accepting security risk, or choosing what a data class owes in controls.*

> For the full framework mechanics (STRIDE/PASTA tables, OWASP assessment, k8s hardening, compliance mapping), see **threat-modeler**. This section holds principal-level judgment: when to model, how to rank, what to accept.

## Core Position

Threat modeling is a **design activity, not a security-team artifact**. If the first time anyone draws trust boundaries is after the code ships, the model is a postmortem wearing a costume. The principal engineer's job is not to run STRIDE workshops — it is to ensure three things happen at the right moments:

1. Boundaries are drawn **before** components (boundary placement dictates component design, not vice versa).
2. Abuse cases are written **alongside** user stories, in the same artifact, by the same author.
3. Every accepted risk is **documented, named, and owned** — "we know, we chose this" beats an undocumented hole by any measure that matters.

Depth is a dial, not a switch. The trigger ladder below decides how much process a change owes.

## When to Threat Model — The Trigger Ladder

Not every change gets a workshop. Calibrate effort to the blast radius of the *decision*, not the size of the diff.

| Trigger | Tier | Effort | Artifact |
|---|---|---|---|
| New trust boundary (first external caller, new privilege level, cross-tenant surface) | T1 | Half-day design review, threat-model page required | One-pager + recorded decisions |
| New auth/authz flow (login, token exchange, delegation, API keys) | T1 | Same — auth mistakes compound across every future feature | One-pager + review sign-off |
| New external integration (third-party API, webhook receiver, data ingress) | T2 | 30–60 min in the design doc | Threats section in design doc |
| Feature touching classified data (see tiers below) | T2 | 30 min, focus on data flows | Data-flow annotation + mitigations list |
| Routine feature inside existing boundaries, existing patterns | T3 | Zero ceremony — checklist discipline in code review | Review comment |
| Infra/config change following an established pattern | T3 | Zero ceremony | Review comment |

Heuristics:

- **Re-review when the answer to "who can call this?" changes.** Diff size is a red herring; a 10-line change that exposes an internal endpoint to the internet outranks a 5,000-line internal refactor.
- **The second feature on a new surface is the dangerous one.** The first gets scrutiny; the second inherits the assumptions silently. When a surface gets its second consumer, re-walk its boundary assumptions once.
- **Auth changes are always T1.** There is no routine auth change. SSO, session handling, and token lifetime bugs affect every user on every endpoint simultaneously.

## Trust Boundaries Before Components

Draw boundaries first, then decide what lives inside them. A trust boundary is any line where data crosses from a less-privileged context to a more-privileged one (or where two privilege domains meet). The canonical set:

| Boundary | Question it forces |
|---|---|
| Internet ↔ your edge | What is authenticated before any app code runs? |
| Browser/client ↔ backend | Nothing the client sends is trusted — including its "user ID" |
| Service ↔ service | Is this call authenticated, or is it network-proximity trust? |
| Tenant ↔ tenant | What separates tenant A's data from tenant B's in this query path? |
| CI/CD ↔ production | What can a pipeline credential do? |
| Admin/operator ↔ user data | What stops support tooling from reading everything? |

Placement rules:

1. **Boundaries are cheap to draw and expensive to move.** The boundary drawn at design time costs a validation function; the one moved after launch costs a migration of every caller's assumptions.
2. **Every boundary needs an enforcement point**, not a convention. "Services trust each other because they're on the same network" is a convention. mTLS, signed service tokens, or per-service credentials are enforcement.
3. **Validate at the boundary, type-narrow immediately.** Data crossing a boundary should be parsed into a trusted type as its first act — the rest of the code should be unable to represent unvalidated input.
4. **Tenant isolation is a boundary, not a query filter habit.** If tenant separation depends on every developer remembering `WHERE tenant_id = ?`, that is a missing boundary. Scope it in the data layer (row-level security, per-tenant schema/connection, or a query-builder that cannot express a cross-tenant read without an explicit escape hatch).

## Abuse Cases as Product Requirements

User stories describe what people should do; abuse cases describe what the adversarial reader will do with the feature. Write them in the same ticket, same document, same authoring session — a separate "security review" later catches a fraction of what authoring-time framing catches.

Format (one line each, added under a "Misuse" heading):

```
As an attacker, I can <action> in order to <gain>.
```

Per-feature prompts that reliably surface abuse cases:

- What can I do with this feature **repeated 10,000 times**?
- What can I do if I control **two accounts** on this system? (sharing, invitation, transfer flows — almost always the answer is "more than either alone")
- What does this feature reveal about **other users** (existence, activity, relationships)?
- What happens when I supply **someone else's identifiers** (IDs from another tenant, emails of real people, opaque tokens observed elsewhere)?
- What does this feature let me do **as an insider** — support staff, contractor, a future employee with forgotten access?
- If this feature emails/notifications/webhooks — can I use it to **send arbitrary content as your brand**?

Each abuse case gets one of three dispositions, written down: **mitigated** (with the mechanism), **accepted** (with the risk record), or **deferred to backlog** (with a ticket, not a shrug). An abuse case with no disposition is an open hole that everyone has agreed to stop looking at.

## Risk Ranking Pragmatics

Likelihood × impact grids fail in practice when "likelihood" is argued rather than calibrated. Use concrete anchors instead.

### Scoring rubric (5×5, anchored)

**Impact (1–5)** — score by worst credible outcome, not expected outcome:

| Score | Anchor |
|---|---|
| 5 | Full data breach of a customer data class; regulatory exposure; auth bypass of admin |
| 4 | Cross-tenant data exposure (partial); privilege escalation within a role |
| 3 | Single-tenant data exposure; authenticated-side DoS; integrity violation of financial records |
| 2 | Unauthenticated information disclosure of non-sensitive data; degraded audit trail |
| 1 | Nuisance, spam surface, cosmetic integrity issues |

**Likelihood (1–5)** — score by attacker effort, which is the only honest proxy at design time:

| Score | Anchor |
|---|---|
| 5 | Trivially scriptable; no auth; findable by automated scanning |
| 4 | Requires an account and modest creativity; visible in the client |
| 3 | Requires multi-step abuse or insider knowledge; subtle parameter manipulation |
| 2 | Requires privileged position or significant custom tooling |
| 1 | Theoretical; chained preconditions that mostly don't co-occur |

**Triage:**

| Score | Disposition |
|---|---|
| ≥15 | Fix before launch. Not negotiable; descope the feature instead if needed |
| 8–14 | Fix or explicitly accept with a risk record; deferral requires a dated ticket |
| ≤7 | Backlog; fix opportunistically, no ceremony |

Calibration rules:

- **Score the system as it will be at launch, not as designed on the whiteboard.** The mitigation that is "planned" does not exist.
- **Aggregate risk is higher than any single risk.** Five independently-scored-4 issues that chain into one attack path is a 5. Ask "what can I do with all of these together?" before ranking.
- **Attackers have time; you have a roadmap.** Likelihood of the trivially-scriptable class approaches certainty over any horizon longer than a quarter. A "low likelihood because nobody has found it" score is a statement about today, not about the system's lifetime.

### Risk acceptance is a decision, not a mood

An accepted risk record is four fields, nothing more:

1. **The risk** — one sentence, concrete ("password reset accepts user-supplied redirect URLs").
2. **Why accepted** — the actual trade ("SSO-only deployment; reset flow unused").
3. **The tripwire** — the condition that revokes acceptance ("if password login is ever enabled…").
4. **The owner and date** — a person who will still be here, and when this is re-examined.

The "would this make the news?" test is a gut-check for impact scores that feel inflated: if the answer is "the headline writes itself" (customer data, admin compromise, spoofed brand communication), the impact score is not a 3 no matter how unlikely it feels. Likelihood is where doubt belongs; never discount impact twice.

## Data Classification Tiers

Classify data at design time; the tier determines the minimum control set. Anything unclassified defaults to T2 — never to T1.

| Tier | Contents | Minimum controls |
|---|---|---|
| **T4 — Secrets/Creds** | Passwords, tokens, keys, session material | Hashed or never stored where avoidable; encrypted at rest with managed keys; no logs, no error messages, no analytics, no client exposure; rotation path designed before first use |
| **T3 — Regulated/PII** | Identity data, payment, health, precise location | Encryption at rest and transit; access logged; retention + deletion designed in; minimal collection (the cheapest control is not having it) |
| **T2 — Sensitive business** | User content, internal docs, behavioral/analytics data | Transit encryption; authenticated access; tenant isolation; export and delete paths for user data |
| **T1 — Public** | Marketing, published content | Integrity controls only (CMS authz); correct caching semantics |

Tier discipline:

- **Data inherits the lowest tier of anywhere it flows.** A T3 field logged to a T1 sink (analytics, error tracker) is T1. Trace data flows, not just storage.
- **T3/T4 data in logs is the most common self-inflicted breach.** Every new field that could carry T3+ data gets an explicit "may this appear in logs?" check at design time, and the log pipeline gets a scrubber if the answer is "maybe."
- **Minimization beats protection.** Every field you decide not to collect has zero breach cost, zero retention cost, zero compliance surface. Ask "would we build a feature to protect this?" — if not, don't collect it.

## Design Review vs Code Review

Both are needed; they catch different failure classes, and using one to cover the other leaves blind spots.

| | Design review | Code review |
|---|---|---|
| Catches | Wrong boundary placement, missing authz *model*, wrong trust assumptions, data-class errors, bad failure-mode choices | Implementation bugs: injection, missing validation on one path, object-level checks forgotten, race conditions |
| Misses | Line-level bugs (correctly implements a flawed design) | The design being wrong (five perfectly secure endpoints forming an insecure whole) |
| Timing | Before implementation begins | Per PR |
| Participant | Author + one senior who wasn't in the design discussions | Author + any reviewer |
| Output | Updated design + threat-model page | Merged code + findings |

The pattern to enforce: **code review verifies the design's rules are followed; design review verifies the rules are right.** A PR reviewer asked "is this secure?" without the design context can only check mechanics. Give reviewers the boundary map (the one-pager) in the PR description for any T1/T2 feature so they can check object-level rules, not just syntax-level hygiene.

## Design-Level Failure Classes

The taxonomy of mistakes that survive code review because every individual line looks fine. These are the classes to name when reviewing designs.

| Class | Mechanism | Design tell |
|---|---|---|
| **Confused deputy** | Privileged component acts on behalf of unauthenticated input (webhook processes "admin" payloads, PDF renderer fetches attacker URLs with internal access) | A component with high privilege accepts instructions from a low-trust channel |
| **Missing object-level authz (IDOR by design)** | AuthN checks who you are; no check that the requested object is *yours*. Every endpoint is individually "authenticated" | API design says "all endpoints require auth" but never says who may access *which instance* |
| **Trust placed in client** | Client-side validation, client-supplied price/role/userID, "the app wouldn't send that" | The design doc's data-flow arrows assume well-behaved clients |
| **Secrets in config** | Credentials in env files, charts, frontends, error messages because "it's internal" | No named owner for secret distribution; config examples with real-looking values |
| **Boundary erosion** | Internal endpoint gradually exposed (SSRF reaches it, dev flag left on, new consumer reuses it) | "Internal" enforced by convention (network location, unlisted route) not by auth |
| **Privilege-granting side channels** | Password reset, invitation, account-merge, export — flows that *change* authorization, designed as if they were ordinary features | Auth-flow features missing from the threat-model page entirely |
| **Race-condition authz** | Check and use are not atomic (revoke session while request in flight; concurrent redemption of single-use token) | Distributed flows with no idempotency or atomicity story for authz state |
| **Aggregate leakage** | Each response is individually harmless; the corpus is not (listing, timing, enumeration) | Design considers single requests; nobody asked "what does the index of these reveal?" |

When reviewing a design, walk this table and ask which classes it has addressed. Silence on object-level authz and privilege-granting flows is the strongest predictor of a real finding later.

## The Minimal Threat-Model Artifact

One page. If it takes more, split per-boundary. Anything that cannot fit this template is a signal the design is doing too many things at once.

```markdown
# Threat Model — <feature/system>, <date>

## Boundaries
(list each trust boundary the feature crosses or creates; one line each on enforcement)

## Actors
(human/automated, their privilege, what they legitimately do)

## Assets
(data by classification tier: T3/T4 fields named explicitly)

## Top-5 Risks
| Risk | Class | L×I | Disposition |
|------|-------|-----|-------------|
| (one line) | (failure class) | (score) | mitigated-by-X / accepted(link) / ticket-# |

## Explicit Non-Goals
(what this model does NOT cover and why — e.g. "DDoS: edge provider owns this")
```

Rules for the artifact:

- **Five risks is a cap, not a floor to pad.** If a model has 15 "top risks," nothing is ranked.
- **Every risk names its failure class** from the table above — class-naming makes mitigation patterns reusable across features.
- **The non-goals section is mandatory.** A model that appears to cover everything covers nothing; the reader must know what trust the model itself deserves.
- **It lives next to the design doc**, gets updated when the boundaries move, and is dead within a year of the feature stabilizing (accepted-risk records are the part that survives into the risk register).

## Anti-Patterns

- **Security theater** — controls that exist to be pointed at (password complexity rules on an SSO-only system, mandatory 90-day rotation on keys nobody can rotate) — activity without risk reduction. Every control should trace to a named threat.
- **Checkbox compliance** — treating the framework (STRIDE, OWASP) as the deliverable rather than the decisions it produces. A completed checklist with no changed design decisions was waste.
- **"We'll add auth later"** — authz retrofitted onto a shipped surface costs an order of magnitude more than designed-in authz, and the retrofit period is unbounded. If a prototype must skip authz, the flag that says so must be load-bearing and ugly (`AUTHZ_DISABLED=true` printed in every response header), not a silent default.
- **Penetration test as design review** — pen tests find implementation bugs at the surface; they cannot tell you the trust model is wrong. Using the pen-test budget to avoid design review buys the cheaper failure.
- **Risk acceptance by silence** — the most common acceptance record is no record. If the risk register has no entry, the risk was not accepted; it was ignored, and ignored risks have no tripwires.
- **Compliance as ceiling** — treating "we passed the audit" as the security target. Audits sample; attackers do not.
