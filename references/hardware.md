# Hardware & the Machine Layer

*Load when: a latency number doesn't add up, cache/NUMA/TLB questions arise, you must choose between native and managed/JIT runtimes, you need to interpret perf/flame-graph output at the hardware level, or a "should be fast" path is mysteriously slow.*

## Core Philosophy

1. **Orders of magnitude beat micro-optimization.** Most "performance work" fails because the author never located the latency regime they were in. Know the ladder below by heart; place every problem on it before touching code.
2. **The cache is the computer.** On modern x86/ARM, a DRAM miss costs 200–300× an L1 hit. Almost all non-obvious performance behavior is memory behavior, not instruction behavior.
3. **Every abstraction has a resident cost.** Syscall boundaries, GC barriers, JIT warmup, dynamic linking — none are free, and all are measurable. A principal engineer prices abstractions, doesn't argue about them.
4. **Measure on the target machine.** Latency ladders are for reasoning; your NUMA topology, CPU frequency governor, and memory interleaving are for deciding.

## The Latency Ladder (memorize this)

Order-of-magnitude costs on a modern x86 server (~3 GHz, Linux):

| Operation | Approximate time | Human scale (1ns = 1s) |
|---|---|---|
| L1 cache hit | ~1 ns | 1 s |
| L2 cache hit | ~4 ns | 4 s |
| L3 cache hit (shared) | ~15–40 ns | 15–40 s |
| NUMA-remote DRAM access | ~100–300 ns | 2–5 min |
| DRAM access (local) | ~80–100 ns | 1.5 min |
| Branch mispredict | ~15–20 ns | 20 s |
| Mutex lock/unlock (uncontended) | ~20–40 ns | 30–40 s |
| NVMe SSD random read | ~50–150 μs | 1–2 days |
| syscall + trivial syscall return (e.g. `getpid` via libc) | ~50–200 ns (with mitigations; ~30–60ns with `vsyscall`/vDSO) | 1–3 min |
| Context switch (thread, same core) | ~1–10 μs incl. cache pollution | 15 min–2 hrs |
| Context switch (process, cold caches) | ~10–30 μs effective | 3–8 hrs |
| Round-trip within same AZ / datacenter | ~100–500 μs | 1–6 days |
| HDD seek | ~10 ms | 4 months |
| Cross-region network RTT (US↔EU) | ~80–150 ms | 3–5 years |

Rules of thumb derived from the ladder:

- **Anything under ~100 ns is "free" relative to a network hop.** Don't shave nanoseconds in code that crosses a wire.
- **A single DRAM miss ≈ 100–200 instructions.** An algorithm with better locality but 2× the instructions usually wins.
- **One lock convoy can cost more than the entire request payload parse.** Contended locks serialize at cache-line granularity, not instruction granularity.

## Memory Hierarchy & Cache Behavior

### Cache lines

- The unit of coherence is the **64-byte cache line** (128 on some Apple/ARM designs for certain ops). Adjacent fields share a line whether you like it or not.
- **Consequence 1 — false sharing:** two threads writing to *different* variables that share a line ping-pong the line between cores. Symptom: a hot loop scales *negatively* with threads. Fix: pad/align (`alignas(64)`, `#[repr(align(64))]`, or field reordering) so per-thread data owns its line.
- **Consequence 2 — struct layout is a performance decision:** group hot fields together, cold fields elsewhere; sort by access frequency, then by size to minimize padding. Splitting one struct into `hot`/`cold` halves is a standard high-yield refactor.
- **Consequence 3 — pointer chasing kills prefetchers:** linked lists, tree walks, and `Vec<Box<T>>` defeat hardware prefetch. Array-of-structs or struct-of-arrays with contiguous access streams at DRAM bandwidth; pointer structures run at cache-miss latency.

### Hardware prefetch and streaming

- Sequential access is prefetched; random access is not. `for` over a `Vec<T>` is ~10–50× faster than walking the same data as a linked list.
- Software prefetch (`__builtin_prefetch`, `_mm_prefetch`) is a last resort — the compiler and hardware are usually right. Try prefetch only after layout changes fail.

### TLB and huge pages

- The TLB caches virtual→physical translations. A standard 4 KiB page means a random walk over a 4 GiB working set touches ~1M pages; a typical L1 dTLB holds ~64–100 entries, L2 TLB ~1–2K. TLB misses add 10–100+ cycles *on top of* the memory access.
- **Transparent Huge Pages (THP)**: 2 MiB pages cut TLB misses 512× per page. Good for large, contiguous, long-lived allocations (JVM heaps, big buffers, databases). Bad for latency-sensitive services in `always` mode — compaction stalls cause multi-ms spikes. Practical defaults: `madvise` per-app; measure before fleet-wide `always`.
- Symptoms of TLB thrash: high `dTLB` miss counts in `perf stat`, flat scaling with buffer size growth that exceeds expectations.

## NUMA

- Multi-socket (and some chiplet/multi-die) systems have per-node memory controllers; remote-node memory costs ~1.5–3× local.
- **First-touch allocation**: memory is placed on the node of the thread that first touches it. A single-threaded allocator warm-up followed by multi-threaded use strands all memory on one node — the classic NUMA bug. Symptom: one socket at 100% memory bandwidth, the other idle; `numastat` shows remote-heavy distribution.
- Practical playbook:
  - Pin threads to cores (`taskset`, `sched_setaffinity`, runtime thread pools) and allocate where you run.
  - Run one service instance per socket with `numactl --cpunodebind --membind` when the workload fits; avoid sharing across the interconnect.
  - Interleaved allocation (`--interleave=all`) is a fine default for bandwidth-bound, latency-tolerant work (streaming, batch).
- NUMA also applies inside one socket on modern AMD EPYC (NPS settings) and in VMs exposing vNUMA. Check `lscpu` NUMA lines before assuming a single flat memory space.

## SIMD / Vectorization

- A 256-bit AVX2 instruction does 8 float ops or 4 int64 ops per cycle; AVX-512 doubles that. Vectorizing a hot loop is often a 4–16× win — bigger than most algorithmic micro-tuning.
- The compiler auto-vectorizes when the loop is provably alias-free and stride-simple. `-fopt-info-vec` (GCC) / `-Rpass=loop-vectorize` (Clang) tell you what it did. **Trust, but verify**: check the vectorizer report before assuming SIMD happened.
- When auto-vectorization refuses (aliasing, reductions with float reassociation, data-dependent branches):
  - Add `restrict`/`__restrict`, `#[inline]` hints, or reassociation flags rather than reaching for intrinsics.
  - Reach for intrinsics or explicit vector libraries only for the 2–3 hottest kernels, and benchmark — intrinsics written badly lose to scalar code.
- **Frequency caveat:** AVX-512 (and to a lesser degree AVX2) can downclock the core. Throughput wins can shrink on power-limited parts; measure sustained, not burst.
- GPUs/accelerators are SIMD taken to the extreme — same rule: move the compute to the data, coalesce memory access, batch amortizes transfer.

## Syscalls, Kernel Boundaries, Context Switches

- A syscall is a mode switch plus (post-Spectre/Meltdown) page-table isolation overhead: ~50–200 ns trivial, microseconds when doing real work. vDSO calls (`clock_gettime`, `gettimeofday`) skip the trap entirely — use them; don't hand-roll `rdtsc` timing unless you must.
- **Batching is the standard answer to syscall tax:** `io_uring`, `epoll` with edge-triggered events, `writev`, bulk syscalls exist because per-op syscalls don't scale. If you issue >~100K syscalls/sec/core, you're paying real CPU for the boundary.
- Context switch direct cost (~1–5 μs register/state) understates the real cost: **cache and TLB pollution**. A switch on a cache-heavy workload can cost 10–100 μs of effective performance while the new thread refills working set.
- Scheduler symptoms vs. fixes:

| Symptom | Likely cause | Fix |
|---|---|---|
| High `cs` in `vmstat`, low CPU util | lock convoy / futex thrash | reduce contention, shard locks, or use lock-free structures |
| `voluntary_ctxt_switches` high on IO thread | blocking IO in hot path | async IO (`io_uring`/epoll) or dedicated IO pool |
| Latency spikes every N ms | CFS scheduling of latency-critical thread | `SCHED_FIFO`/isolation, or co-locate less; pin and measure |
| Throughput drops with more threads | false sharing or oversubscription | pad hot data; size pools to cores |

## ELF Binaries & Dynamic Linking

- A dynamically linked binary resolves symbols at load (`LD_BIND_NOW`) or lazily via PLT/GOT. Lazy binding costs a few ns per first call per symbol and breaks branch prediction/inlining across the boundary.
- **Hot-path rule:** cross-DSO calls can't be inlined and pay PLT indirection. For latency-critical libraries, static-link or LTO-across-boundaries; for plugins, accept it.
- Startup cost: dynamic loading of hundreds of `.so`s costs 10s–100s of ms and page faults. Serverless/CLI tools care — static musl/`ldflags -s` binaries start ~10× faster.
- Symbol visibility: default-exported symbols prevent whole-program optimization. `-fvisibility=hidden` + explicit exports is the default stance for libraries.
- Debugging aids worth knowing cold: `ldd`, `readelf -d`, `LD_DEBUG=libs`, `perf probe` on PLT stubs.

## JIT vs AOT: Priced Tradeoffs

| Dimension | JIT (JVM, V8, .NET, BEAM JIT) | AOT/native (Go, Rust, C/C++, GraalVM-native) |
|---|---|---|
| Peak throughput | Equal or better (profile-guided, speculative opts, deopts) | Predictable; misses runtime specialization |
| Warmup | 10 s–minutes of interpreted/baseline tier | Instant |
| Latency tail | Warmup + GC + deopt spikes | Stable p99 from t=0 |
| Memory | Higher (metadata, code cache, dual interpreter+compiled) | Lower |
| Deployment | Ships bytecode, needs runtime | Single binary, smaller attack surface |

Decision heuristics:

- **Long-lived, warm services:** JIT's peak throughput and adaptive optimization win; amortize warmup with prewarming (JVM: class data sharing, AOT caches like AppCDS/AOT cache).
- **CLI tools, serverless/cold-start, sidecars:** AOT wins outright; warmup dominates.
- **Tail-latency-critical (p99.9) paths:** JIT deopts and GC pauses are structural risks; consider AOT or tuned GC (ZGC/Shenandoah sub-ms pauses) and prove the tail empirically.
- **BEAM/Erlang note:** preemptive scheduling on the VM gives soft-real-time fairness rare among JIT runtimes; per-process GC keeps pauses tiny — a reason Elixir/Phoenix holds p99 well.

## eBPF: What It Is and When to Reach For It

- eBPF = sandboxed, verifiable programs attached to kernel hooks (XDP, tc, tracepoints, kprobes, LSM). Runs in-kernel at near-native speed, JIT-compiled. Powers `bpftrace`, `bcc`, Cilium, Katran, Parca/Pyroscope.
- **Reach for it when:**
  - You need kernel-side telemetry without kernel modules or reboots (`perf`-class profiling, off-CPU analysis, TCP retrans attribution).
  - You need per-request network processing at line rate (LBs, filtering, per-flow metrics) that iptables/userland can't sustain.
  - Security runtime policy (seccomp-class enforcement with richer context — see `tracee`, `falco`).
- **Don't reach for it when:** a userspace metric, `perf`, or a log line answers the question. eBPF programs have verification constraints (bounded loops, no unbounded pointer arithmetic) that make complex logic painful; CO-RE/libbpf helps but doesn't remove the ceiling.
- Minimum fluency for a principal: read `bpftrace` one-liners, know that `offcputime` exists (blocking ≠ running), and understand that XDP runs *before* the network stack (earliest drop point).

## Device & IO Hierarchy

| Tier | Latency (random read) | Relative cost | Notes |
|---|---|---|---|
| Registers | ~0 | — | compiler's domain |
| NVMe SSD | 50–150 μs | $$ | ~500K–1M+ IOPS; the standard server disk |
| SATA SSD | 100–300 μs | $ | legacy |
| Network block storage (EBS gp3, cloud disks) | 0.5–5 ms | $–$$ | per-instance IOPS/throughput caps dominate; burst-credit exhaustion is the classic outage |
| HDD | 5–15 ms | cheapest | sequential-only workloads, cold archives |

Practitioner rules:

- **fsync is the number that matters, not read latency.** NVMe fsync ~100 μs–1 ms; network-backed volumes often fsync-serialize and degrade under sync-heavy writes (databases, WALs). Know your volume's IOPS cap and burst model before capacity planning.
- **The network is a device.** Cross-AZ "disk" (EFS, NFS, object storage) is 10–100× NVMe latency. Treat distributed filesystems as sync network calls in latency budgets.
- Page cache makes reads "free" until the working set exceeds RAM — then you fall off a cliff. Size RAM to working set before buying IOPS.

## Failure-Class Taxonomy

| Class | Signature | First diagnostic |
|---|---|---|
| False sharing | Scaling collapses at 2+ threads; per-thread counters/flags adjacent | `perf c2c`; pad and re-measure |
| NUMA-remote allocation | One socket saturated; throughput ~50–70% of expectations | `numastat -p <pid>`, pin + re-measure |
| TLB thrash | Large working set, slower than bandwidth math predicts | `perf stat -e dTLB misses`; huge pages |
| Cache-miss-bound algorithm | Flame graph dominated by loads, flat IPC (~0.1–0.3) | `perf stat` IPC; restructure data layout |
| Lock convoy | High involuntary context switches, serial region dominates | off-CPU flame graph; shard lock |
| Syscall tax | High `%sys` in CPU profile | `strace -c`; batch/amortize |
| GC pressure | Allocation-heavy flame graph, tail spikes | allocation profile; reduce garbage, size generations |
| THP compaction stall | Multi-ms latency spikes, `compact_stall` in `/proc/vmstat` | `madvise` mode, measure |
| Deopt storm (JIT) | p99 spikes after code-path changes, "optimized" never engages | JIT logs (`-XX:+PrintCompilation`, `--trace-deopt`) |
| Burst-credit exhaustion | Cloud volume throughput cliff under load | cloud IOPS/burst metrics |

## Anti-Patterns

- **Micro-optimizing the wrong tier.** Replacing a hash map with a perfect switch statement while every access misses cache is theater. Fix the regime, then the instruction.
- **Benchmarking on a laptop and shipping to a NUMA server.** Frequency scaling, SMT, cache sizes, and NUMA differ enough to invert conclusions. Benchmark on target hardware or don't conclude.
- **Trusting theoretical bandwidth.** STREAM numbers are for contiguous streams; your random-access workload gets a fraction. Measure with *your* access pattern.
- **Treating SMT as 2 cores.** SMT siblings share L1/L2 and execution ports: ~1.2–1.4× aggregate, and contention makes it *worse* for latency-sensitive pinning. Pin latency-critical threads away from busy siblings (`/sys/.../thread_siblings_list`).
- **Reaching for lock-free/intrinsics as defaults.** A padded mutex that never contends beats a clever ring buffer nobody can debug. Prove contention first.
- **Ignoring compiler/vectorizer reports.** "It should vectorize" is not a measurement; read the report, check the IPC.
- **Huge pages everywhere.** THP `always` on a latency-sensitive fleet is how you get 10 ms compaction stalls at 3 a.m.
- **Interpreting a profiler's leaf as the cause.** Cache misses make *unrelated* hot functions look expensive. Check IPC and miss counters before rewriting the leaf.

## Quick Diagnostic Sequence

1. `perf stat` (or platform equivalent): IPC, cache misses, branch misses, context switches. IPC < ~0.5 ⇒ memory-bound; IPC > ~1.5 ⇒ compute-bound.
2. On-CPU flame graph: where cycles go. Off-CPU flame graph: where time *waits* (`offcputime`).
3. `perf c2c` if multi-threaded scaling is off; `numastat` if multi-socket.
4. Place the dominant cost on the latency ladder; optimize only if it's both dominant *and* in a tier you control.
5. Re-measure after each change with the same workload; keep before/after numbers in the PR.
