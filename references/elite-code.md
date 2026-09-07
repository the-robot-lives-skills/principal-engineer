# Elite Code

*Load when: design review, API design question, review standards, merge-bar dispute, when to refactor vs rewrite, technical debt decision, complexity or abstraction judgment, "is this good code" evaluation.*

The judgment layer of code quality. Sibling skills own mechanics (refactoring-engineer owns refactor patterns, devops-engineer owns pipelines); this file owns the standards a principal engineer applies when deciding what "good" means, what blocks a merge, and what to leave broken on purpose.

> For refactor mechanics (interface-first decomposition, shims, strangler patterns, parallel migration), see **refactoring-engineer**. This section holds the judgment layer: when, why, and to what bar.

## Core Philosophy

1. **Invariants outrank interfaces.** An interface is a promise about shape; an invariant is a promise about truth. Design truth first, shape second.
2. **Most bugs are invariant violations wearing a bug costume.** Null where non-null was assumed, duplicate state that drifted, ordering assumed but not enforced. Fixing the bug without fixing the invariant's enforceability is scheduling the recurrence.
3. **The review bar is a budget, not a wish list.** You cannot block merges on everything you'd improve. Rank what blocks; advise the rest; let the ranking be visible.
4. **Complexity is spent, never saved.** Every abstraction, layer, and indirection costs future readers. Spend it only where it removes more complexity than it adds.
5. **Debt is a financial instrument.** Sometimes the right call is borrowing. The failure mode is not taking on debt — it's taking it on without recording the principal, the interest rate, and the due date.

## Invariants-First Design

### The practice

Before writing an interface for a module, write its invariant list. If you cannot write one, the module has no identity — it's a bag of functions, and its behavior will be reinvented by every caller.

```
Module: Ledger
Invariants:
  I1: account.balance is a pure function of the append-only transaction log
  I2: no transaction is visible to readers before it is durable
  I3: every mutation records actor + idempotency key
Owned by: this module (callers must not mutate balance directly)
Enforced by: private state, single write path, property test P-Ledger-*
```

Rules that follow:

- **Every module names its invariants and its owner.** "Owner" means: who is allowed to enforce/break it. Invariants owned by "everyone" are owned by no one — they will be violated within two quarters.
- **Push each invariant to the narrowest enforceable point.** A type system check beats a runtime check beats a code-review convention beats a comment. The best invariant is one the compiler or the data shape enforces for free.
- **Write the violation story.** For each invariant: what happens when it breaks (crash loudly, quarantine, alert)? Silent continuation of a broken invariant is the worst answer.
- **Property tests target invariants, not features.** A feature test says "this input works"; an invariant property says "no input can make this false." Invest in the second.

### Failure-class taxonomy: how invariant rot presents

| Class | Symptom | Root cause | Fix class |
|---|---|---|---|
| Invariant leakage | Callers must call `init()` before `use()` in the right order | Enforcement point too late; init should be the constructor | Move enforcement earlier (type/constructor) |
| Duplicate truth | Two fields/tables/stores disagree | Derived state not derived (stored) | Make one a pure function of the other, or single-writer |
| Ghost ordering | Works when A happens before B, corrupts otherwise | Order assumed, never declared | Serialize the path or make order irrelevant (idempotent/commutative) |
| Nulls from nowhere | Crashes downstream of a boundary | Boundary returns "optional" informally | Make the type optional explicitly at the boundary only |
| The comment contract | `# NOTE: don't call this concurrently` | Invariant enforced by prose | Enforce with a lock, single-flight, or API shape |

When a bug report arrives, classify it against this table before fixing. If it lands in a class, the fix is the class fix plus the instance fix — otherwise the class regenerates instances.

## API Design Judgment

### Rules with teeth

| Rule | Test | Cost of violating it |
|---|---|---|
| **Make illegal states unrepresentable** | Can a caller construct a value your module must then reject? | Every such state becomes a runtime error, a test case, and a support ticket, forever |
| **Command-query separation** | Does every method either do something OR return something, not both with hidden state change? | Callers cache/memoize the query half and silently skip the command half |
| **Designed error surface** | Are the error cases enumerated in the signature/docs, or is it "throws on failure"? | Callers write catch-alls; real failures get swallowed |
| **Few types, deep** | Can you explain the module in one sentence? Does it hide real work? | Shallow wrappers ("managers") multiply indirection without hiding anything |
| **Symmetric lifecycle** | Every `open` has one `close`; every `subscribe` an `unsubscribe`; ownership is explicit | Leaks, double-frees, and "who owns this?" archaeology |
| **No peeking** | Can callers do the right thing without reading your source? | Your internals become your public API after one release |

### Versioning and evolution contracts

- **Additive is safe; reductive is a breaking change even when types say otherwise.** Removing a field callers ignore, narrowing a precondition, tightening validation, adding a required parameter — all breaking. The test is behavioral, not typological.
- **Publish the deprecation story with the feature.** New API ships with: what it replaces, what happens to the old path (supported N releases, warned, removed), and the migration one-liner. An API without an evolution story is a one-way door you've signed.
- **Prefer tolerating readers, strictness on writers.** (Postel, applied honestly.) Accept extra/unknown input fields; never emit them; reject ambiguous writes loudly.

### The sprout test

Before approving an interface, ask: **could this interface survive its 5th caller?**

| Signal | Verdict |
|---|---|
| The first caller has to transform data before and after every call | It won't — the transforms will be copied 5 times, then someone abstracts them into the wrong place |
| Two existing callers already need different flags for the same operation | It won't — a 5th caller needs a 3rd flag, and flags compose into a boolean maze |
| The happy path reads top-to-bottom in one screen | It might |
| Error handling is the same shape for every caller | It might |
| You can name what the module does NOT do in one sentence | It will |

Failing the sprout test is not a reason to build for 5 hypothetical callers — it's a reason to fix the *shape* now, while there's exactly one caller to migrate.

## Refactor vs Rewrite vs Leave It

Decision table. Evidence column is mandatory: no entry to "refactor" or "rewrite" without it.

| Situation | Decision | Required evidence |
|---|---|---|
| Works, ugly, changes ~never | **Leave it.** Ugly code that doesn't change has zero interest accruing | Change frequency < ~1 touch/quarter over trailing 2 quarters |
| Changes often; each change requires understanding the whole module | **Refactor** at the seam the changes actually cross | Change log showing edits fan across the file; onboarding time > 1 day to first safe change |
| Defect rate concentrated; each fix causes 1+ regressions | **Refactor** the invariant enforcement (usually not the whole module) | Bug linkage: N% of defects in M% of code, fixes regress |
| Behavior must change fundamentally; new model differs from old in data shape, not logic | **Rewrite behind the old interface** (strangler) | Written spec of new model; migration plan with dual-run or cut-over criteria |
| "Nobody understands this code" but it works and rarely changes | **Leave it**, write a doc if touched | Fear is not evidence; check the change log |
| Core path too slow, and the cause is the architecture (not hot spots) | **Rewrite** the path only, with an interface-preserving shim | Profile showing hot spots are structural (cross-boundary chatter), not local inefficiency |

Rules of engagement:

- **Never rewrite without a strangler seam.** Big-bang rewrites lose to the old system's accumulated bug fixes. The old system keeps taking traffic while the new one earns it.
- **Refactor the enforcement point, not the symptoms.** If a class of bug recurs, the refactor that pays is the one that makes the class impossible — not the cleanup of the latest instance.
- **Timebox exploratory rewrites.** A rewrite spike gets a budget (days, not weeks) and a kill criterion defined before starting.

## Code Review Bars

### What blocks a merge vs what's advisory

Priority order is strict. A lower item never blocks on its own, and a higher item always outranks a lower one:

| Rank | Concern | Blocks merge when | Merely advisory |
|---|---|---|---|
| 1 | **Correctness** | Any input where behavior differs from spec/intent | Style of the fix |
| 2 | **Invariants** | New code can violate a stated invariant of any module it touches | A weaker-but-working enforcement point |
| 3 | **API/interface shape** | New surface fails the sprout test badly, leaks internals, or has no error story | Naming, parameter order, niceness |
| 4 | **Tests** | New behavior has no test that would fail without it; invariant has no property/negative test | Coverage percentage, test style |
| 5 | **Naming/readability** | Never blocks (unless the name asserts something false about behavior) | Everything here |

Operating rules:

- **Review the diff's intent, not its style.** If you're suggesting rewording, ask whether the suggestion changes what the code does or guarantees. If not: advisory, one line, optional for the author.
- **"Nit:" prefix or it doesn't count against the author.** Any comment not prefixed `Nit:` is a request the author must address or explicitly decline in writing. This makes the blocking set legible.
- **Review turnaround targets:** first response < 4 working hours on merge-gated PRs; full review < 1 working day; > 400-line diffs get a design doc review first, not a line review.
- **Author's duties:** diff self-review before requesting (you will catch ~30% yourself), description states intent + how it was tested, and PRs land within ~1 week or rebase — stale reviews review the wrong code.
- **Disputes escalate to the invariant list, not to seniority.** "Does this violate a named invariant or the error contract?" is decidable. "I'd do it differently" is not a blocker.

### Reviewer checklist (concrete questions)

1. What input breaks this? (Name one, or accept it's untested.)
2. Which invariants does this code touch, and are they enforced at the same strength as before?
3. What does the error path return — and would a caller do the right thing with it?
4. If this interface grows 4 more callers, what copies?
5. What test fails if this diff is reverted (behavior) vs merely deleted (coverage theater)?
6. Is any new state duplicated, derived-but-stored, or order-dependent?

## Complexity Budgeting

### Heuristics with numbers

| Heuristic | Number | Rationale |
|---|---|---|
| Working-set size | ≤ 7 moving parts a reader must hold to understand a function's behavior | Beyond this, comprehension requires tools, not reading |
| Function cyclomatic complexity | > ~10 means extract decision tables/data, not necessarily functions | Splitting a big `switch` into three functions hides the table; making it data actually simplifies |
| Abstraction introduction | Rule of three: abstract on the 3rd concrete instance (2nd if the instances are structurally identical and stable) | Rule of one/two produces wrong abstractions that cost more than the duplication |
| Abstraction ceiling | Rule of five-ish: > 5 implementations of one interface means the abstraction is really a configuration language — consider data, not code | Wrong tool; behavior matrices in code do not review well |
| Dependency depth | Prefer wide-and-shallow over deep; flag call chains > ~5 frames for feature work | Every frame is a context switch during debugging |
| Layer count | ≥ 5 layers between HTTP and DB in a service is a smell; each must hide real variability | Anemic layering = complexity without encapsulation |
| Review diff size | ~400 lines is the comprehension ceiling; larger diffs get design review + staged landing | Defect-detection rates fall off a cliff beyond this |

### Dependency direction rules

- **Dependencies point toward stability.** Unstable (changing) code depends on stable (interface/domain) code, never the reverse. If your domain types import your web framework, the direction is wrong.
- **No cycles, ever, at the module level.** A cycle means two modules are really one module with a bad seam — merge or extract the shared concept.
- **Interfaces live with consumers, not providers.** The caller defines the narrow interface it needs; providers implement. This is the single highest-leverage dependency rule.

## Technical Debt as a Portfolio

### The register is the practice

Debt that isn't written down isn't debt — it's ambient guilt that accrues silently and gets repaid at random times by whoever trips over it. Maintain a debt register (a doc, an issue label, anything queryable) with one row per item:

| Field | Example |
|---|---|
| Principal | What it costs to fix now (estimate, effort units) |
| Interest rate | What it costs per period (extra time per change touching it, incident probability, onboarding drag) |
| Trigger to repay | "When payments module gets its next feature" / "when p99 > 800ms" / "before the next hire touches it" |
| Risk if unmanaged | Correctness risk vs friction risk (different tolerances) |

### Interest-rate framing

- **High-interest debt** sits on paths that change weekly or in correctness-critical paths — repay soon, it compounds.
- **Low-interest debt** sits in stable corners — carrying it for years is rational; repaying it is vanity.
- **The interest is paid by every future change.** Estimate it per-change ("every API change now touches 3 layers, ~half a day"), not as a vague malaise. Concrete numbers drive prioritization; vibes do not.

### When debt is the right call

Take the loan deliberately when ALL hold:

1. The fast path buys a real, dated advantage (a launch, a pivot, unblocking a dependency).
2. The debt is confined (you can name the blast radius) and the register row exists at the moment the debt is created.
3. The repayment trigger is written down with a date or event.
4. Nobody downstream inherits the debt unknowingly — the debt is visible in the code (a `DEBT:` comment linking the register row), not just in tribal memory.

### Anti-Patterns

| Anti-pattern | Smell | Correction |
|---|---|---|
| Premature abstraction | One implementation behind an interface "for flexibility" | Inline until rule of three; the second concrete case is when the abstraction designs itself |
| God interface | 20+ method interface, most callers use < 5 | Split by consumer need (interface segregation); large surface = large blast radius per change |
| Invariant leakage | Setup-order contracts, "call init first" docs | Move enforcement to construction/type level |
| The rewrite whale | Multi-quarter rewrite with no traffic behind a seam | Kill or strangle; land value weekly or the org stops believing |
| Coverage theater | Tests assert mocks, not behavior; deletion of product code doesn't fail any test | Test observable behavior + invariants; property-test the invariants |
| Review nihilism | "LGTM" rubber stamps, or reviews that block on style | Enforce the Nit: protocol; escalate disputes to named invariants |
| Debt denial | "We don't have tech debt, we just move fast" | Debt exists wherever behavior and design have diverged; the register names it |
| Debt maximalism | Debt-free as an ideology; every corner refactored on contact | Interest-rate framing: stable ugly code is an asset, not a sin |

## Quick Reference: The Principal's Bar

- Name the invariants before the interface; enforce at the narrowest point.
- Illegal states unrepresentable; errors designed, enumerated, impossible to ignore.
- Sprout test on every new surface; refactor enforcement points, not instances.
- Review bar: correctness > invariants > API shape > tests > naming; `Nit:` or it blocks.
- Abstract on three; distrust interfaces with five implementations.
- Dependencies point toward stability; interfaces live with consumers.
- Every debt item has a principal, an interest rate, and a written repayment trigger.
