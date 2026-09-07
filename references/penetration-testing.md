# Penetration Testing (Authorized)

*Load when: a pentest report came back and findings need triage, you are scoping or preparing for an authorized test, you must decide between red team / external pentest / bug bounty, or you are verifying that security fixes actually landed.*

> This section covers authorized-testing methodology and defensive triage only. It never produces exploit code or bypass techniques. For framework-level threat analysis, see **threat-modeler**.

## Core Philosophy

1. **Authorization is the product.** A test without written scope is not a pentest — it is an incident you caused. Everything else in this section assumes a signed rules-of-engagement document exists first.
2. **Findings are failure classes, not incidents.** A finding means a *class* of defect the design allowed. The deliverable is the structural fix that retires the class, never a patch for one endpoint.
3. **The report is an input; the remediation is the output.** Teams that "complete" a pentest by filing the PDF have bought insurance paperwork, not security.
4. **Severity is impact × reachability × exploitation friction**, calibrated to *your* system, not a vendor's default CVSS. A textbook-critical on an air-gapped admin host is not a textbook-critical here.
5. **Verify fixes by retest, not by ticket closure.** A closed ticket with no retest evidence is an unverified claim.

## Authorization and Scoping

No test begins without all of the following. If any item is missing, the answer is "not yet."

| Artifact | What it pins down | Why it matters |
|---|---|---|
| Written authorization | Who authorized, on whose authority, for which systems, effective dates | Legal cover; turns testing from intrusion into due diligence |
| Rules of engagement (RoE) | Techniques allowed/excluded, data-handling rules, escalation contacts, time windows | Prevents the tester from "discovering" your fragile payment path at 2am with no one on call |
| Scope boundary list | Explicit in-scope hostnames, CIDRs, accounts; explicit out-of-scope list | Ambiguity always resolves against you; third parties (SaaS, DNS) are out of scope by default |
| Safe-harbor language | Signed statement that authorized activity won't trigger legal or account-level retaliation | Required for bug bounty and third-party testers; internal tests need it less but benefit from it |
| Emergency stop protocol | Kill-switch contact, response SLA, what "stop" means (halt everything, preserve state) | You will need it once; define it before you do |
| Data handling agreement | Where evidence lives, retention period, encryption, destruction | A test that leaks customer data in its own artifacts has failed |

**What happens without it:** you are doing unauthorized access under most computer-misuse laws regardless of intent; cloud providers may terminate accounts; even a "friendly" finding destroys trust. Internal engineers testing their own employer still need scope agreed in writing — production data, shared staging, and third-party integrations are the usual tripwires.

**Scope-boundary rules of thumb:**

- Name systems explicitly. "The API" is not a scope; `api.example.com` and its backing services are.
- Include the *blast radius*: if testing service A legitimately corrupts the shared database of service B, B must be in scope or the test design must isolate state.
- Third-party components (Auth0, Stripe, a vendor's webhook receiver) are out of scope — testing them is someone else's authorization to give.
- Production is testable but changes the design: read-mostly validation, rate floors, and off-peak windows go in the RoE.

## Methodology Phases

Planning-level flow. Each phase has an owner and an exit criterion — phases without exit criteria bleed into each other and produce noise.

| Phase | Activity | Exit criterion |
|---|---|---|
| 1. Recon | Inventory assets, DNS, exposed services, leaked credentials (OSINT), public code exposure | Asset inventory the *owner* confirms is complete |
| 2. Threat surface mapping | Data-flow diagram, trust boundaries, entry points, roles and privilege levels | Mapped surface that the threat model (see **threat-modeler**) accepts |
| 3. Test design | Prioritized test matrix: which failure classes, on which surfaces, with which depth | Signed-off matrix mapped to RoE constraints |
| 4. Controlled validation | Execute per matrix; log every action with timestamps for later correlation | Findings with reproduction steps and evidence, severity-rated |
| 5. Remediation report | Findings triaged, root causes classed, fixes assigned with owners and deadlines | Accepted remediation plan — not merely a delivered document |

**Opinionated rules:**

- Recon output is *reconciled with the CMDB/terraform state*, not just collected. Assets the owner doesn't know about are themselves a finding (usually the highest-severity one).
- Test design happens *before* execution, in writing. Improvised testing is how RoE violations happen.
- Every validated finding records: reproduction steps, evidence, affected surface, failure class (see taxonomy below), and the *design-level* root cause.
- During validation, exploitability is demonstrated at minimum-viable proof level. The purpose of controlled validation is to prove the defect exists, not to showcase depth of compromise.

## Reading and Triaging a Pentest Report

Incoming reports — from external vendors, internal red teams, or bounty submissions — get triaged before anyone touches code.

### Triage workflow

1. **Deduplicate and class findings.** Five findings often share one root cause (e.g. "no object-level authz" appearing as five endpoints). Fix the class once.
2. **Re-validate claims.** Reproduce each finding on current main. Reports age; code moves; some findings were against staging configs that never shipped.
3. **Calibrate severity to your context** (table below).
4. **Assign one owner per failure class**, not per finding.
5. **Set retest expectations at assignment time** — the fix isn't done until the retest passes.

### Severity calibration

| Vendor says | Ask | Might become |
|---|---|---|
| Critical | Is the affected surface reachable by the actual threat actor? Is the data actually sensitive? | Critical → High (admin-only surface) |
| High | Does the exploit require precondition the design already forbids? | High → Medium/Low |
| Medium | Is there a compensating control the tester didn't model (WAF, egress rules, short token TTL)? | Medium → Low or accepted-risk |
| Low / Info | Does it indicate a missing class of control that will matter later? | Low → Medium (trend finding) |

Severity can move *up* too: a "low" XSS on an admin console where admins can pivot to billing is critical. Calibration is bidirectional; vendor defaults are a starting point.

### Common false-positive patterns

| Pattern | Why it's usually FP | When it isn't |
|---|---|---|
| Scanner flags a missing header | Mitigated elsewhere (CSP elsewhere, no user content) | Header is genuinely load-bearing |
| Version-based CVE match | Patched backport, or component not reachable | Version string is accurate and reachable |
| "Verbose error messages" | Errors don't leak secrets or structure attackers need | Stack traces reach untrusted users |
| Rate-limit finding on idempotent public data | No harm from enumeration of public info | Enumeration enables account takeover or scraping PII |
| TLS scan findings on internal-only listeners | Threat model puts that listener inside a trust boundary | The boundary is softer than the threat model claims |

Rule: a false positive must be *disproven with evidence*, not waved away. "That's fine" is not triage.

### Remediation ownership

- Fix owners are engineering owners of the surface, never "security team." Security verifies; engineering fixes.
- Every class gets: root cause, structural fix, regression test plan, and a deadline proportional to calibrated severity (Critical: days; High: the sprint; Medium: the quarter; Low: backlog with a review date).
- Accepted risks are *written down* with an expiry date. "We decided to accept it" without a review date is an unmanaged risk.

## OWASP Top 10 as Failure Classes

Each class: the design-level root cause and the structural fix. No payload discussion — the fix is architectural, which is why it belongs in a principal engineer's scope.

| # | Failure class | Design-level root cause | Structural fix |
|---|---|---|---|
| A01 | Broken access control | Authz decided ad hoc per endpoint/handler; object ownership checked sometimes | Server-side object-level authorization in **one choke point** (policy layer / middleware over the data layer); deny-by-default; tests assert cross-tenant denial |
| A02 | Cryptographic failures | Ad hoc crypto choices; plaintext data classes undefined | Data-classification table (what is secret/confidential/public); one vetted crypto boundary per class; TLS everywhere as configuration, not code |
| A03 | Injection | Untrusted data concatenated into interpreted contexts (SQL, OS, HTML, LDAP) | Parameterized/bound interfaces as the *only* sanctioned path; linters and review bar reject string-built queries; context-aware output encoding at the template layer |
| A04 | Insecure design | Missing abuse cases; functionality designed only for the happy path | Abuse-case review in design phase (see **threat-modeler**); rate/abuse limits designed in, not bolted on |
| A05 | Security misconfiguration | Defaults shipped; debug surfaces on; permissive CORS "temporarily" | Hardened baseline images/IaC; config drift detection; debug endpoints fail closed in prod builds |
| A06 | Vulnerable components | No SBOM; deps never audited; abandoned libraries | Automated dependency audit in CI (fail on known-critical); upgrade cadence; vendored-code ownership |
| A07 | Auth failures | Hand-rolled credential handling; missing MFA on privileged paths | Standard identity provider/protocol; MFA mandatory for privileged roles; credential-stuffing resistance (rate + breach-password checks) |
| A08 | Integrity failures | Unsigned artifacts; unverified updates; deserialized untrusted data | Signed build artifacts end-to-end; schema-validated structured deserialization only; supply-chain provenance |
| A09 | Logging/monitoring failures | Security events unlogged; alerts never fire; logs tamperable | Auth/security events are first-class telemetry (see **telemetry.md**); alert on auth anomaly classes; append-only log sinks |
| A10 | SSRF | Server fetches user-supplied URLs; internal network implicitly trusted | Egress allowlists for server-side fetchers; internal services authenticate callers; block link-local/metadata ranges at the network layer |

The common thread: **every class is fixed by making the safe path the only path.** Per-endpoint discipline decays; choke points and defaults don't.

## Auth, Session, and Crypto Failure Classes

Recurring design mistakes, each with the structural correction.

| Failure class | What goes wrong | Structural fix |
|---|---|---|
| Session fixation | Session ID accepted from URL/pre-auth and retained post-auth | Rotate session identifier at every privilege change; sessions never enter via URL |
| Token storage mistakes | JWTs in localStorage (XSS-exfiltratable); tokens in URLs (referrer/log leakage) | HttpOnly+Secure+SameSite cookies for browser sessions; short-lived access tokens; refresh tokens rotation-bound |
| Missing server-side session validation | Stateless tokens trusted until expiry even after revocation | Revocation-critical actions check a denylist/version server-side; keep token TTL short enough that revocation lag is bounded |
| Algorithm confusion | Verifier accepts algorithm from the token itself (alg-swap confusion) | Pin algorithms in configuration; verifier ignores token-embedded algorithm hints |
| Weak randomness | `rand()`/time-seeded PRNG for tokens, reset codes, ids | CSPRNG as the only sanctioned randomness; code review rejects otherwise |
| Missing key rotation | One long-lived key forever; rotation = outage | Key-ID versioning from day one; scheduled rotation rehearsed; rotation is a routine deploy, not an event |
| Password handling | Fast hashes, unsalted, or plaintext recovery flows | Argon2id/bcrypt-class with per-record salt; recovery flows never reveal account existence; no password hints |
| Privilege-check shadowing | "Is logged in" checked where "owns this object" was needed | One typed authz API (`authorize(actor, action, resource)`); grep-able; its tests prove denial paths |

## Red Team vs External Pentest vs Bug Bounty

| Dimension | Internal red team | External pentest | Bug bounty |
|---|---|---|---|
| Best for | Testing detection/response, not just prevention; continuous pressure | Point-in-time depth on a defined surface; compliance signals | Long-tail surface coverage at variable cost |
| Scope control | Full, negotiated internally | Contractual, tight | Program policy; loose by nature |
| Cost shape | Fixed team cost | Fixed per-engagement | Pay-per-valid-finding |
| Cadence | Continuous / campaign-based | Annual or per-major-release | Always-on |
| Limitation | Needs maturity + separation from the builders | Snapshot; stale on ship | Noise triage burden; lowest-skill floor findings |
| Typical trigger | Post-incident, before high-risk launches, testing the blue team | Compliance calendar, pre-launch gate, customer contract | Mature public surface with triage capacity |

**Decision rule:** compliance deadline or customer contract → external pentest. Launching a novel high-risk surface → pentest first, then consider red-team campaign. Broad public attack surface + working triage team → bug bounty layered on top. None of these substitute for the failure-class fixes above; they measure, they don't repair.

## Remediation Verification

- **Retest doctrine:** every Critical/High fix gets an explicit retest (same class, same surface) by someone other than the fix author. Medium/Low get class-level verification via the regression suite.
- **Regression tests for security fixes are mandatory.** The test asserts the *denial*: cross-tenant access returns not-found/forbidden, malformed input is rejected, revoked token fails. A security fix without a test that fails on the old code is not done.
- **Track by class, not by finding.** The metric that matters: are we still producing this failure class in new code? Recurrence means the structural fix (choke point, baseline, lint rule) didn't take.
- **Close the loop with the tester.** Retest results go back to whoever reported — external vendors retest findings cheaply if asked during the engagement window; bounty reporters verify fixes eagerly.
- **Post-engagement review (1 hour):** which failure classes were new vs known? Known-and-unfixed classes point at process debt, not this report.

## Anti-Patterns

| Anti-pattern | Why it fails | Do instead |
|---|---|---|
| Testing without written scope | Legal exposure; RoE violations; uncontrolled blast radius | No signature, no test — reschedule |
| Treating the report as the deliverable | PDFs age; unfixed findings are accepted risk by default | Remediation plan with owners and dates is the deliverable |
| Fixing symptoms (one endpoint, one input) | The class regenerates elsewhere next sprint | Fix the choke point; add the class-level regression test |
| Cargo-cult severity (accept vendor CVSS as-is) | Mis-ordered fix queue; real criticals wait behind paper ones | Calibrate to reachability and context before scheduling |
| Pentest-right-before-launch only | Findings arrive when change is most expensive; fixes get band-aided | Test design early; pentest mature surfaces; keep bounty/continuous coverage after |
| "We passed the pentest" as a security claim | Absence of findings ≠ absence of defects; scope was narrow | Track classes fixed and time-to-remediate as the security metric |
| Letting scanners auto-file tickets unreviewed | Triage debt; real findings drown in false positives | Human triage with the false-positive table above |
| Skipping the retest | Closed ≠ fixed; regressions reintroduce classes silently | Retest gate before ticket closure, evidence attached |
