# Performance Engineering

*Load when: p99/p95 latency regression, "why is this endpoint slow", hot-path optimization, flame graph interpretation, GC or memory pressure, throughput ceiling, profiling a service, capacity planning before a launch.*

## Core Philosophy

1. **Measure before touching anything.** An unmeasured optimization is a coin flip with production as the table. The baseline you skip is the evidence you'll wish you had.
2. **Optimize the p99, not the mean.** Users experience the tail; the mean hides it. Every latency discussion starts with the percentile that hurts.
3. **One change, one measurement.** Bundled changes produce unattributable results. If you change three things and get 40% improvement, you learned nothing reusable.
4. **The bottleneck moves.** Fixing the current one reveals the next. Budget for iterations, not a single fix — and know when the next bottleneck is "the architecture," which is a different conversation.
5. **Cheap correctness beats expensive cleverness.** The best hot-path optimization is usually removing work (cache, precompute, don't do it), not doing the same work faster.

## The Measurement Method

Five steps, in order, every time:

| Step | Action | Failure mode if skipped |
|---|---|---|
| 1. Define the target | Concrete number: "p99 < 300ms at 500 rps" | "Make it faster" — unfinishable |
| 2. Baseline the unmodified system | Reproduce load (k6, vegeta, wrk) + capture profile | No before/after; claims unverifiable |
| 3. Form one hypothesis | "p99 comes from DB round-trips in the render loop" | Fishing expeditions |
| 4. Change exactly one thing | Smallest change that tests the hypothesis | Unattributable results |
| 5. Re-measure under identical load | Same profile + same load generator params | Fixtures differ from reality |

Rules of evidence:

- Record numbers (even in a PR comment): baseline p50/p95/p99, after, delta. "Feels faster" is not a result.
- Re-run the baseline after any environment change (deploy, dependency bump, config). Baselines rot.
- Load tests against prod-shaped data volume. 10k rows hides every problem that exists at 10M.

## Latency Numbers Every Engineer Should Have

Rough, order-of-magnitude — for sanity-checking any architecture:

| Operation | Latency |
|---|---|
| L1 cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| Redis/memcached GET (same DC) | ~0.1–0.5 ms |
| Intra-region network round trip | ~0.5–2 ms |
| Cross-region round trip (US↔EU) | ~80–150 ms |
| SSD random read (NVMe) | ~0.1 ms |
| Spinning disk seek | ~10 ms |
| Local function call | ~1–10 ns |
| Serialize/deserialize a small JSON object | ~1–10 μs |
| TLS handshake (resumed) | ~1 RTT (~1–10 ms) |
| Full TLS handshake | ~2 RTTs |
| Database simple indexed query (same DC) | ~0.5–2 ms |
| Page fault (minor/major) | ~1 μs / ~10 ms |

Corollaries worth internalizing:

- A cross-region call from a request handler puts a hard floor on your latency budget. Count network hops in the critical path before profiling anything.
- Ten sequential 2ms queries = 20ms; ten parallel = 2ms. Chatty-sequential is the most common avoidable latency source in service code.
- Anything called once per request × N items (N+1) scales latency linearly where the design implied constant.

## Reading a Flame Graph

A flame graph stacks call frames; **width = share of CPU time (or samples), not call count**. Read it:

1. **Width of the base frame** is total time — scan top-down for wide *leaf* frames. The leaf is where the time actually goes.
2. **Plateaus** (wide flat sections) are your targets. A tall thin tower is a deep call chain with little total time — ignore it.
3. **Compare two flame graphs** (baseline vs. after) rather than reading one in isolation — `flamegraph.pl --diff` or a differential viewer. Deltas show what your change actually did.
4. **Off-CPU vs on-CPU**: a CPU flame graph shows where threads *compute*. If CPU is low but latency is high, you need an off-CPU/wall-time profile (eBPF `offcputime`, thread dumps, scheduler traces) — the time is spent waiting, and the graph won't tell you on what.

Gotchas:

- Randomized stack sampling merges identical frames; recursion can look misleading.
- Inlined/deoptimized JIT frames (JVM, V8) can distort attribution — profile with the same JIT state as production (warmup included).
- Debug symbols matter: stripped Go binaries or Erlang without line-level info give coarse attribution.

## Bottleneck Class Taxonomy

Diagnose the class from the signature before picking a tool.

| Class | Signature | First diagnostic | Typical fix |
|---|---|---|---|
| **CPU-bound** | High CPU utilization; latency scales with load; on-CPU flame graph has a fat leaf | on-CPU profile | Algorithm/data-structure change; reduce work; move to faster path |
| **IO-bound** | Low CPU, high latency; threads/processes blocked in wait states | off-CPU profile, IO stats (`iostat`, wall-time profile) | Batching, parallelism, async IO, caching |
| **Allocation-bound** | Frequent GC pauses; latency spikes periodic; allocation flame graph wide in alloc sites | GC logs, alloc profiling (`pprof -alloc_space`) | Reduce allocations; object reuse; tune GC only after reducing garbage |
| **Lock/contention-bound** | Low CPU, high latency, no IO wait; off-CPU time stacks on lock/mutex frames; throughput plateaus while CPU idles | off-CPU profile grouped by wait channel; `perf lock`; BEAM: scheduler utilization | Shrink critical sections; shard locks; lock-free structures; partition state |
| **Queueing** | Latency grows non-linearly as arrival rate rises; server "healthy" until it suddenly isn't | Little's Law check: L = λ × W | Add capacity, shed load, backpressure — adding workers past the knee makes it worse |
| **Network/serialization** | Latency dominated by payload size or hop count; small in service, large end-to-end | Distributed trace span breakdown | Batch, compress, trim payload, co-locate, cut hops |
| **Database** | Same query fast in isolation, slow under load; plan flips at volume | `EXPLAIN ANALYZE`, slow query log, pg_stat_statements | Index, rewrite query, fix N+1, connection pool sizing |

Little's Law as a triage tool: at 500 rps with p99 of 1s you need ~500 requests in flight. If your worker pool or connection pool is 50, requests are queueing on it — no amount of code optimization fixes that.

## USE Method (Utilization · Saturation · Errors)

For every resource in the request path (CPU, memory, network, disk, connection pools, thread pools, BEAM schedulers), check:

| Check | Question | Red flag |
|---|---|---|
| Utilization | % busy over the interval | Sustained >80% for stateful resources |
| Saturation | Queued work waiting | Queue depth > 0 for any sustained period |
| Errors | Failed operations | Any nonzero rate on the happy path |

Run it top-down: service → its processes → its hosts → their hardware. The first saturated resource in the path is usually your answer; everything "slow" downstream of a saturated resource is a symptom.

## Per-Ecosystem Gotchas

### BEAM / Elixir

- **Scheduler collapse**: when all schedulers are busy and work queues grow. Symptom: latency climbs, CPU pegged, no single hot function. Check `:msacc` (microstate accounting) and `:scheduler.utilization`. Busy-wait loops and `Process.sleep(0)` spin loops are classic causes.
- **Dirty schedulers**: NIFs and `:erl_nif`-heavy work (crypto, JSON at scale, image processing) run on dirty schedulers or block clean ones. A misbehaving NIF stalls *all* schedulers, not just one process. Profile with `:eflambe`, `perf` on the VM, or `:msacc`.
- **Large binaries (>64KB) are refc binaries**: shared heap, refcounted. Accumulating them without prompt GC (especially in long-lived processes) causes memory bloat binary GC alone can't fix. Watch `:erlang.memory(:binary)`; force GC (`:erlang.garbage_collect`) or restructure to avoid holding refs.
- **ETS contention**: a single ETS table is a global serialization point on write-heavy paths (`write_concurrency` helps but does not make it free). `ets:info(Tab, queue)` backlog is the tell. Fix by sharding into N tables (Shards-style) or moving to per-process state.
- **Process mailbox backlog**: unbounded mailboxes convert backpressure failure into memory growth + latency. Watch message queue lengths (`:erlang.process_info(pid, :message_queue_len)`); bound with `GenServer` timeouts and explicit demand (GenStage).

### Go

- **GC pacing**: Go's GC is concurrent but allocation-heavy code pays in assist time (goroutines paused to help GC). Check `GODEBUG=gctrace=1`; high assist fractions mean reduce allocations, not tune GOGC first.
- **Goroutine leaks**: a goroutine blocked forever on a channel that nobody closes. Symptom: RSS climbs slowly, goroutine count in pprof grows monotonically. `goroutine` profile + `runtime.NumGoroutine()` trend.
- **False sharing**: hot counters on adjacent struct fields serialized across cores via cache-line ping-pong. Symptom: scaling stops at 4–8 cores, no lock in the profile. Fix: pad (`_ [64]byte`) or shard counters.
- **Mutex vs RWMutex**: RWMutex has higher constant costs and helps only for read-heavy, long-critical-section cases. Benchmark before reaching for it.

### JVM

- **GC pauses**: G1 default target 200ms; anything above that on latency-sensitive paths is a finding. Check `gclog` / JFR. Very long pauses often mean humongous allocations (objects > half a region) — usually a fat array or cache.
- **JIT warmup**: first-N-requests latency is compilation, not your code. Benchmarks must include warmup (JMH does this properly); prod regressions after deploys are often just JIT recompiling — compare warm steady-state.
- **Stop-the-world suspects beyond GC**: safepoint pauses, biased-lock revocation (pre-15), classloading. JFR (Java Flight Recorder) shows all of them; a GC-only view lies.

### Node / V8

- **Event-loop blocking is the disease**: any single synchronous operation (JSON.parse of a big payload, crypto sync calls, tight loop) blocks *every* request. Symptom: all percentiles degrade together under load. Profile with `--cpu-prof` or `perf_hooks.monitorEventLoopDelay`; fix by moving heavy work to worker threads or splitting it.
- **Async overhead is real but bounded**: awaiting adds microseconds. Chatty `await`-in-a-loop (sequential) is the actual cost — `Promise.all` the independent calls.

### Python

- **The GIL caps a single process at one core** for pure-Python work. CPU-bound → multiprocessing or native extensions (which release the GIL: numpy, most C libs). Threads help only IO-bound code.
- **Interpreter overhead**: hot loops in pure Python are 10–100× slower than the equivalent C path. Vectorize (numpy), push down (Rust/C extension), or accept it — profiling tells you which spots are worth it (`py-spy` for zero-instrumentation sampling).

### Rust

- **Rarely CPU-bound by accident.** The usual suspects are IO design (sync-in-async blocking the runtime worker), and accidental clones/allocations in hot loops (`#[derive(Clone)]` sprinkled everywhere). Check with `cargo flamegraph` / `tokio-console` (for task stalls).
- **Blocking in async**: `std::fs` or heavy CPU inside an async task starves the tokio runtime's workers — other tasks wait with nothing "wrong" in a CPU profile. Use `spawn_blocking`. `tokio-console` shows task wait times directly.

### Database-Adjacent (any language)

- **N+1 queries**: ORM lazy-loading in a loop. Signature: latency scales with result size; DB sees many tiny identical-shaped queries. Fix eager loading or batched fetch (`WHERE id = ANY($1)`). The single highest-yield fix in most service codebases.
- **Missing index**: full scan visible in `EXPLAIN` (`Seq Scan` on large tables). But check selectivity first — an index on a low-cardinality column can be slower than the scan.
- **Plan flip**: query fast at 10k rows, slow at 10M because the planner switched plans (or stale statistics). `pg_stat_statements` trend + re-`ANALYZE`. Signature: "it got slow gradually, no deploy explains it."
- **Connection pool exhaustion**: latency uniform across *all* queries, pool wait metrics climbing. Fix pool size (from Little's Law math, not vibes) or cut query time — pooling past DB capacity just moves the queue.

## Tool Table

| Ecosystem | On-CPU profile | Off-CPU / waits | Alloc / memory |
|---|---|---|---|
| BEAM | `:eflambe`, `:eprof`, `perf` on VM | `:msacc`, scheduler utilization, `recon` | `:erlang.memory`, `recon` bin leaks |
| Go | `pprof` (cpu), `perf` | `pprof` (block, mutex), `offcputime` (eBPF) | `pprof` (heap, alloc_space) |
| JVM | async-profiler, JFR | JFR (wait/park events), thread dumps | JFR alloc events, heap dump |
| Node | `--cpu-prof`, clinic | `perf_hooks.monitorEventLoopDelay`,clinic doctor | `--heapsnapshot-signal`, memlab |
| Python | `py-spy` (sampling) | `py-spy dump`, asyncio debug mode | tracemalloc, memray |
| Rust | `cargo flamegraph`, `perf` | `tokio-console`, `offcputime` | `dhat`, `jemalloc` stats |
| DB | `pg_stat_statements`, `EXPLAIN ANALYZE` | lock waits (`pg_locks`) | bloat / table stats |
| Cross-service | distributed tracing spans (which hop owns the latency) | queue depth per hop | GC/memory dashboards per hop |

Distributed-tracing rule: before profiling *code*, profile the *request path*. A trace that says "80% of the 900ms is the DB call to `orders`" collapses a codebase-wide hunt into a one-query investigation. Trace first, flame graph second.

## Decision Table — Where to Start

| Symptom | Start here |
|---|---|
| One endpoint slow, others fine | Distributed trace of that endpoint → widest span |
| Everything slow under load | USE scan on the service's resources; find the saturated one |
| Everything slow all the time, load-independent | Config/env/dependency diff; N+1 introduced by a recent change |
| Latency spikes periodically | GC logs, cron/backup overlap, connection pool churn |
| Latency grows over days | Memory leak / table bloat / plan flip — check trends, not snapshots |
| Throughput plateaus below target | Queueing analysis; worker/pool sizing vs Little's Law |
| Fast in dev, slow in prod | Data volume, connection topology (hops!), JIT warmup, cold caches |

## Anti-Patterns

- **Optimizing before measuring.** The most common performance "work" produces no measurable improvement and permanent complexity.
- **Micro-benchmarking unrepresentative code.** A tight-loop benchmark of function X tells you nothing if X is 1% of request time. Profile first; only then micro-benchmark the leaf the profile implicates — and keep production-shaped input.
- **Tuning GC when the bug is N+1.** GC pressure is usually a symptom of allocation volume; allocation volume is usually a symptom of doing redundant work. Fix the work first.
- **Chasing the mean.** Improvements to p50 that leave p99 untouched rarely change user experience or page SLOs.
- **Caching without an invalidation story.** Every cache needs an answer to "when is this wrong, and what's the blast radius when it is." A stale cache bug costs more than the latency it saved.
- **Adding concurrency to a queueing problem.** More workers into a saturated shared resource (DB, downstream service) increases queue time and can tip the downstream over. Identify the saturated resource; scale *that*, or shed load.
- **Benchmarking on a laptop and shipping the conclusion.** Different core counts, cache sizes, and noisy neighbors invalidate the numbers. Re-baseline on prod-shaped hardware or don't extrapolate.
- **Premature p99 obsession on batch paths.** Batch jobs have throughput SLOs, not latency SLOs. Optimize for the metric the system actually promises.
