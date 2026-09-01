# Scale & Distributed Systems

*Load when: designing a service for growth, choosing a queue or async pattern, deciding whether/how to shard, duplicated or out-of-order events, arguing about consistency, or a service keeps falling over under load.*

This is the pragmatics file: what to actually build, in what order, with numbers. The doctrine is simple — **most "scale problems" are queue, retry, or consistency problems wearing a costume**, and the correct first move is almost never sharding.

## Core Doctrine

1. **Model for access patterns, not entities.** At scale, the query *is* the schema. Write the top 5 queries first; the data layout falls out of them.
2. **Latency is a budget, not a property.** Every call chain has a total budget; distribute it explicitly or the tail owns you.
3. **Failure under load must be graceful.** A system that queues forever is a system that dies forever. Bounded queues + load shedding > heroic capacity.
4. **Exactly-once is an application contract, not an infrastructure feature.** At-least-once delivery + idempotent handlers is the only pattern that survives contact with reality.
5. **Defer partitioning until a number demands it.** Sharding spends complexity you will want for actual product work. See the "Scale Later" table before designing any sharding scheme.

## Data Modeling at Scale

### Access-pattern-first modeling

| Step | Action | Output |
|---|---|---|
| 1 | List top 5 queries by frequency × criticality | Ranked query list |
| 2 | For each: cardinality, latency budget, consistency need | Query contract |
| 3 | Denormalize/duplicate data so each query = 1 lookup (or 1 index hit) | Physical layout |
| 4 | Assign write path: who updates the duplicates, transactionally or async? | Write plan |

Rules of thumb:

- **One lookup per hot query.** If a hot path needs a join, pre-join (materialize) instead. Joins at scale are a symptom of modeling for storage, not access.
- **Duplicate write-heavy data rarely; read-heavy data freely.** A value read 10,000× per write can live in 3 places. A value written 10,000× per read should have one home.
- **Secondary indexes are write amplification.** Every index multiplies write cost and widens hot-spot risk. At 10k+ writes/sec, audit every index against an actual query.

### Hot partition / hot key analysis

Failure classes, in order of commonality:

| Class | Symptom | Cause | Fix |
|---|---|---|---|
| Celebrity key | One shard at 100%, others idle | One entity gets all traffic (top user, trending item) | Cache the hot value; add suffix-salting (append shard nonce, fan out, merge reads) |
| Monotonic key | Last shard hot, all writes queue there | Timestamp/ID-ordered keys (append-only logs, `created_at` indexes) | Hash the shard key; or randomize prefix and sort at read time |
| Clock-aligned burst | Periodic saturation | Cron jobs, hourly rollups hitting the same rows | Stagger with jitter; write to staging keys, roll up async |
| Read amplify | DB CPU fine, network saturated | One logical read fans into N storage reads | Batch/fan-out server-side; denormalize into one document |

Diagnose before fixing: per-shard QPS + p99 per shard. "The database is slow" is usually "shard 7 of 8 is slow."

## Sharding & Partitioning

### Strategy selection

| Strategy | Use when | Pain |
|---|---|---|
| **Range** | Data has natural order AND queries are range scans (time series, log arcs) | Hot tail; resharding = moving ranges |
| **Hash** | Uniform load matters; lookups are point queries by key | No range queries; resharding moves almost everything (unless consistent hashing) |
| **Directory** | Arbitrary placement; need to move individual tenants | Lookup service = extra hop + its own failure mode |
| **Consistent hashing** | Cluster membership changes (elastic, autoscaled) | Rebalancing machinery; still no range scans |

### Resharding doctrine

- Design the shard key so you **never** have to change it. Changing a shard key = full rewrite of the dataset. If torn between two keys, pick the one with higher write cardinality (user_id over tenant_id for user-facing hot paths).
- **Prefer logical sharding from day zero** (N=1024 logical buckets mapped onto M physical nodes) over physical sharding. Resharding physical → physical moves data; resharding logical → physical remaps a table.
- Reshard with **dual-write + backfill + cutover**, never a big-bang migration: (1) dual-write old+new, (2) backfill history, (3) verify counts/checksums, (4) flip reads, (5) drop old. Each phase reversible.
- For multi-tenant SaaS: **shard by tenant only when tenants are wildly heterogeneous** (one tenant = 100× another's load). Otherwise per-tenant routing tables give isolation without sharding machinery.

### Do you actually need to shard?

Gate on numbers, not vibes:

| Signal | Threshold | Action first |
|---|---|---|
| Working set vs RAM | >70% of hot set evicts continuously | More RAM, better indexes, cache tier |
| Write throughput | >~5k writes/sec sustained on a single primary | Read replicas (won't help writes), then partition writes |
| Dataset size | >1–2 TB with poor pruning | Partition by time first (drop old partitions) |
| Blast radius | Compliance/tenant isolation required | Separate cluster per class, not per-tenant sharding |

## Queues & Async Processing

### Delivery semantics

| Semantic | Reality | Build |
|---|---|---|
| At-most-once | Fire-and-forget; loses work on crash | Only for loss-tolerant data (metrics, presence) |
| At-least-once | Default for every real queue | **Idempotent consumers are mandatory** |
| Exactly-once | Marketing for at-least-once + dedup; transactional outbox only within one broker's transactions | Don't chase it; use idempotency keys |

### Idempotency design

- **Key choice:** client-supplied request ID (dedupe at API edge) or `(entity_id, event_id, event_version)` composite (dedupe in consumers). Never server-generated timestamps.
- **Dedup window sizing:** store processed keys for **≥ 2× max redelivery delay**. Practical default: redelivery maxes at ~15 min → keep dedup records 24h, TTL'd, in the same store as the data when possible (conditional write `INSERT ... ON CONFLICT DO NOTHING` beats a separate dedup store that can diverge).
- **Idempotency is stateful:** handler must produce the same side effects when replayed. Check-then-act races need conditional writes or unique constraints, not just a "have I seen this?" map read.

### Poison messages & DLQs

Failure taxonomy:

| Class | Signature | Handling |
|---|---|---|
| Transient | Times out, succeeds on retry | Retry with backoff; nothing special |
| Permanent (poison) | Fails identically every attempt — bad payload, schema drift, missing FK | Max-retry cap (typically 3–5) → DLQ with original metadata + error trace |
| Computational overload | Fails only under batch pressure | Rate-limit the consumer, don't DLQ |
| Dependency down | Fails on a downstream outage | Circuit breaker pauses the consumer; messages age, don't fail |

DLQ contract: every DLQ has (a) an alert on arrival, (b) a replay tool, and (c) an owner. A DLQ that only accumulates is a silent data-loss system with extra steps.

### Queue sizing

- **Bounded queues everywhere.** An unbounded queue is a crash with a delay. Bound at what a consumer can drain in its SLA window: `max_depth ≈ consumer_rate × acceptable_delay`.
- Target steady-state depth near **zero**. A queue that sits at 5k items is a throughput deficit, not a buffer.
- **Lag is the SLA, not depth.** Alert on `oldest_message_age`, not message count — 100k tiny messages at 2s lag is healthy; 10 messages 40 min old is an outage.

## Backpressure

| Mechanism | Where | Rule |
|---|---|---|
| Bounded queues | Every producer→consumer hop | Reject/fail-fast when full; never block forever |
| Load shedding | Entry point | Under overload, drop lowest-priority work by class (probe > user-request > batch) |
| Admission control | Expensive operations | Concurrency limiter (semaphore) sized to the resource, not to hope |
| Graceful degradation | Feature level | Pre-decide what turns off first (recommendations before checkout) |

Doctrine: **fail fast beats queue forever.** A caller that gets an immediate 429 can retry intelligently; a caller that hangs for 60s poisons its own timeout budget and the upstream's. Shed at the edge, shed explicitly (429/503 with `Retry-After`), and shed *before* the system is down, not after.

Overload triage order: (1) is the consumer actually running? (2) is it stuck on a dependency? (3) is throughput just lower than ingress? Only after triage decide: scale out, shed load, or shed features.

## Consistency Pragmatics

### What consistency do you actually need?

| Data | Needed guarantee | Typical implementation |
|---|---|---|
| Money, inventory, auth | Strong (serializable or careful SI) | One primary, transactions, unique constraints |
| User-visible writes (profile, posts) | Read-your-writes | Session pinning / version tokens |
| Feeds, counts, aggregates | Eventual (seconds) | Async rollup, accept skew |
| Search/analytics indexes | Eventually consistent, lag-bounded | Index async; alert if lag > 5 min |
| Cross-service state | Saga / outbox | Never 2PC across services |

CAP in practice: partitions are rare but certain; the real daily trade is **PACELC** — between partitions you're trading latency vs consistency. Strong consistency across regions costs a round-trip in the hot path. Most systems should be: **strong within a service/domain, eventual across services, read-your-writes for the user session** gluing it together.

### Read-your-writes patterns

1. **Sticky sessions** (route user reads to the primary/owning shard for N seconds after a write) — simplest, breaks on failover.
2. **Version tokens** (return an update timestamp; client sends it; replica rejects/redirects if stale) — portable, more code.
3. **Write to primary, read from primary** for that entity class until lag < threshold — brute force, fine for small hot sets.

### Conflict resolution

- Prefer **last-writer-wins with a wall-clock + version check** only when conflicts are genuinely rare and lossy merges acceptable (user profile fields).
- Counters/sets: use CRDT-style commutative merges (increment, union) rather than storing absolute values on multiple nodes.
- Detect conflicts explicitly (version vectors or `updated_at + expected_version` conditional writes); silent LWW across partitions is a data-loss bug filed as a design decision.

## Replication Lag Failure Classes

| Class | Symptom | Root cause | Mitigation |
|---|---|---|---|
| Speed mismatch | Lag grows with write rate | Single replay thread can't keep up | Parallel apply, reduce write fan-out, batch |
| Bloat | Replica disk/CPU spikes, lag spikes | Long transactions, huge single transactions | Chunk big writes (<10k rows per txn) |
| Failover amnesia | New primary missing writes | Async replication + promotion | Semi-sync replication for critical data; accept the latency |
| Read skew | User sees their write vanish then reappear | Round-robin reads across lagging replicas | Read-your-writes (above); lag-aware routing (lag > 1s → drain replica from pool) |
| Lag spiral | Lag ↑ → stale reads → retries → more writes → lag ↑↑ | Retry traffic amplifying load | Circuit-break reads to replicas beyond lag threshold; backoff |

Alert on **lag seconds**, not bytes behind. Threshold: reads route away at >1s; page at >30s on a replica serving reads.

## Caching at Scale

| Pattern | Use when | Watch for |
|---|---|---|
| Cache-aside (default) | Read-heavy, tolerant of staleness | Stampede on hot-key expiry; negative caching (cache the miss too) |
| Write-through | Reads must not see stale data, writes tolerate latency | Write latency; cache larger than DB needs |
| Write-behind | Write-heavy, tolerable loss window | Data loss on crash — bound the window, know what you lose |
| Refresh-ahead | Predictable hot keys | Wasted refreshes on cold keys |

**Stampede protection** — required, not optional, for any key serving >100 req/s:

1. **Single-flight** (per-process mutex so one request rebuilds while others wait) — first line, cheap.
2. **Stale-while-revalidate** (serve stale, refresh async) — best UX; requires accepting bounded staleness.
3. **Distributed lock on rebuild** — last resort; adds a coordination hop and its own failure mode.
4. **Jittered TTLs** (base ±10%) always — synchronized expiry is a self-inflicted DoS.

TTL doctrine: TTL is a staleness bound, not a performance knob. Set it to the staleness users tolerate, not to "as long as possible." Cache-aside + short TTL + single-flight beats cache-aside + huge TTL + stampedes.

Negative caching: cache "not found" with a short TTL (30–60s) or every miss on a hot nonexistent key hits the DB — a scrape/enumeration vector turns into an outage.

## Retries, Circuits, Timeouts

### Timeout budgeting

For a call chain A→B→C: total budget fixed (say 800ms for a user-facing request); distribute with **residual** semantics, not equal splits:

```
A→B timeout: 500ms
  B→C timeout: 300ms (residual minus B's own work)
```

Rules:
- **Child timeout < parent remaining budget**, always. A child that can outlive its parent wastes its work and holds resources.
- Reserve ~20% of the budget at the top for serialization, network, and rendering — don't hand out 100%.
- Propagate deadlines (deadline headers), not just per-hop timeouts; otherwise each hop resets the clock and a 5-hop chain can take 5× budget.

### Retry doctrine

| Rule | Value |
|---|---|
| Retries per hop | ≤ 2 (3 attempts total) |
| Backoff | Exponential with **jitter** (full jitter: `random(0, min(cap, base × 2^attempt))`) |
| Retry budget | Cap aggregate retries at ~10–20% of request volume (client-side token bucket) |
| Retry only | Idempotent operations, or carry an idempotency key |
| Never retry | Non-idempotent ops without keys; when upstream returned 429/overload (respect `Retry-After`) |

### Failure classes

| Class | Mechanism | Fix |
|---|---|---|
| **Retry storm** | Failure → retries → load ↑ → more failures | Retry budgets + jitter + circuit breakers; retries amplify outages ~3× by default |
| **Thundering herd** | Recovery/cron/expiry synchronizes traffic | Jitter everything: TTLs, cron minutes, backoff |
| **Cascading timeout** | Slow dependency consumes every caller's budget | Fail fast: circuit breaker opens after N consecutive timeouts |
| **Split brain** | Two nodes each believe they're primary | Fencing tokens / quorum leases; never trust a self-declared leader without a quorum witness |

Circuit breaker defaults: open after 5 consecutive failures (or 50% error rate over a 10s window), half-open probe after 30s. The breaker protects *you* from a dead dependency and *it* from your retries — both matter.

## The "Scale Later" Decision Table

Build nothing below until the number on the left is true. Every row built early is complexity paid forever and debugging surface added now.

| Premature build | Build it when | What to do instead now |
|---|---|---|
| Sharding | Sustained write >5k/s or working set >> RAM | Vertical scale, indexes, cache tier |
| Microservices split | Team >15 engineers or deploy-coupling pain is real | Modular monolith with hard module boundaries |
| Multi-region active-active | Users on 2+ continents and RTO/RPO demands it | Single region + CDN + backups |
| Event sourcing | Audit/replay is a product requirement | Outbox + append-only audit log |
| Custom queue infra | Existing queue misses a *named* requirement | Managed queue + idempotent consumers |
| Consistent hashing layer | Nodes change membership weekly | Fixed shard count, logical buckets |
| Hand-rolled caching layer | Standard cache-aside hits its ceiling | Redis/Memcached + stampede protection |
| Exactly-once pipeline | A regulator or ledger demands it | At-least-once + idempotency keys |

Counterweight: **three things worth doing from day one** because retrofitting them is brutal — bounded queues, idempotent handlers, and a shard-safe data model (no monotonic hot keys, logical bucketing ready). Those are cheap now and impossible later; everything else in this file can wait for numbers.

## Anti-Patterns

- **Premature sharding** — "it should scale" is not a shard key. Sharding before the table above triggers costs you range queries, transactions, and operational surface forever.
- **Exactly-once as a queue feature** — trusting broker marketing; duplicates arrive during exactly the network partitions where it matters. Idempotency lives in your consumer.
- **Unbounded queues as "buffering"** — a queue that absorbs spikes is a delay you impose on users; a queue that absorbs sustained overload is a slow crash. Bound everything.
- **Equal timeout splits** — every hop at 500ms means a 5-hop chain takes 2.5s and the tail takes 10. Budgets are residual and top-down.
- **Retries without jitter or budgets** — synchronized retries are a DDoS you launch on yourself during the outage.
- **Caching without stampede protection** — one hot key expiring during a traffic peak is the outage it was installed to prevent.
- **Reading/writing through N services for one transaction** — distributed transactions via orchestration euphemism. Keep the transactional boundary in one store; publish events via outbox.
- **Lag-blind read scaling** — adding replicas to fix read load while round-robining across 30s-stale replicas trades an outage for silent data corruption.
- **Alerting on queue depth instead of age** — depth without consumer-rate context alarms on healthy bulk jobs and sleeps through a stalled consumer.
