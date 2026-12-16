# forge workspace

Shared development workspace for the RAMforge and forgeCORE projects.

```text
RAMforge/   RAMforge runtime, planner, accounting, CLI/TUI
forgeCORE/  safe Rust bindings and integration layer over llama.cpp/ggml
native/     external llama.cpp/ggml checkout and build (not tracked)
```

`RAMforge → forgeCORE → llama.cpp/ggml` is the dependency direction. RAMforge
must not call native llama.cpp/ggml symbols directly or depend on `forge-sys`.

The three Git repositories are independent:

- workspace root → `NeonMC23/forge` (this snapshot)
- `RAMforge/` → `NeonMC23/RAMforge`
- `forgeCORE/` → `NeonMC23/forgeCORE`

Nested `.git/`, native source/build trees, models, caches, and build outputs
are excluded from this snapshot. See [WORKFLOW.md](WORKFLOW.md) for the local
engineering and publication policy.

## Crash consistency, calibration and diagnostics closure (2026-12-15)

R10.17-C6C added durable pending optimization transactions with baseline-context
recovery, real child-process kill coverage across apply/verification/decision/
rollback/outcome, combined supervisor/session/config/journal/registry recovery,
chronological calibration/validation split with abstention and baseline
comparison, and runtime-status metric provenance with explicit unsupported
values. Workspace tests: 1113 passed, 0 failed, 86 ignored; real Qwen2.5-1.5B
runtime 34 passed, KV 1 passed. The 7,200-second soak was not run; no experiment
exists and R10-E-33 remains incomplete.

Evidence: [RAMforge R10.17-C6C handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17C6C_CLOSURE_2026-12-15.md).
`forgeCORE` required no change.

## Overnight soak handoff (2026-12-12)

R10.17-C6 added a committed overnight workflow, `scripts/run_overnight_soak.sh`,
over the existing Rust soak harness: detached setsid workload and monitor,
command-line process ownership, identity-mismatch detection, list/status/resume/
stop/verify/report, and a self-contained artifact directory. Smoke tests covered
detachment, duplicate rejection, monitor resume without workload restart, safe
stop, and rejection of a short run. The actual 7,200-second experiment is left
for the user to launch; R10-E-33 remains incomplete.

Evidence: [RAMforge R10.17-C6 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17C6_OVERNIGHT_2026-12-12.md).
`forgeCORE` required no change.

## Soak hardening and closure attempt (2026-12-11)

R10.17-C5 hardened the independent soak harness with command-line process
ownership, identity-mismatch detection, monitor PID lifecycle, checkpoint
sequence/CPU, and safe stop. It added a combined config/registry recovery test,
extended runtime-status with session/workload/operation state (explicit nulls for
unavailable live request/KV/GPU metrics), and produced a new 22-record
chronological calibration set (86.36% coverage, 8.77% MAPE). The mandatory
7,200-second soak remains unexecuted; no two-hour claim is made.

Evidence: [RAMforge R10.17-C5 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17C5_FINAL_2026-12-11.md).
`forgeCORE` required no change.

## Independent soak harness (2026-12-11)

R10.17-C4 added an independently managed soak experiment CLI (`ramforge soak`)
with a durable manifest, ownership lock, PID verification, detached checkpoint
monitor and start/status/stop/verify lifecycle. A smoke experiment validated
duplicate-start rejection, status and clean stop; a reusable 256-request workload
is committed. The actual 7,200-second run has not been executed, so R10-E-33
remains incomplete and no two-hour claim is made.

Evidence: [RAMforge R10.17-C4 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17C4_FINAL_2026-12-11.md).
`forgeCORE` required no change.

## Autonomous-optimization continuation (2026-12-11)

R10.17-C3 chained automatic candidate generation directly into the closed-loop:
one command generated and GEP-arbitrated candidates, applied one, ran a real
verification session, and automatically promoted it (202.88 → 256.53 tok/s,
+2644 bps, config v10). It also completed a seven-phase session-transition fault
matrix (before-pause through after-resume), with every continuation recovering
both old and new workloads under the target configuration. The mandatory
7,200-second continuous soak was attempted but stopped after 325 seconds due the
campaign execution window; it remains incomplete.

Evidence: [RAMforge R10.17-C3 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17C3_COMPLETION_2026-12-11.md).
`forgeCORE` required no change.

## Session-replacement continuation (2026-12-11)

R10.17-C2 implemented real supervisor-driven session replacement: admission
pause, old-workload drain, configuration commit, new session identity, admission
resume and an after-pause crash with authorized recovery. It also added
closed-loop optimization that applies a candidate, runs a real verification
session, evaluates it and automatically promotes or rolls back (real +2537 bps
promotion and a rejection+rollback). The mandatory two-hour continuous soak was
still not achieved; the 29.2-minute R10.14 campaign remains longest.

Evidence: [RAMforge R10.17-C2 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17C2_CONTINUATION_2026-12-11.md).
`forgeCORE` required no change.

## Operational-maturation milestone (2026-12-11)

R10.17 added a drain-boundary admission pause to continuous sessions (active work
finishes, pending arrivals are rejected explicitly, reservations/sequences
reconcile to zero) and a unified runtime-status command spanning supervisor
state/health, active configuration, journal health, operation-registry
generation/problems and feedback state. It also revalidated the R10.16 transition
plans, automatic candidate generation and config/operation reconciliation.

Evidence: [RAMforge R10.17 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_17_OPERATIONAL_2026-12-11.md).
Supervisor-driven drain/restart, automatic post-apply promotion, refreshed
calibration and the mandatory two-hour soak remain incomplete; `forgeCORE`
required no change.

## Runtime-completion milestone (2026-12-11)

R10.16 added a typed session-transition contract (new-session adoption,
drain-then-restart, migration and resource-overlap rejection), bounded automatic
candidate generation with failure/cooldown memory and real application, and
cross-subsystem reconciliation between the configuration store and durable
operation registry. A real config-write-without-operation crash window is
detected and repaired with durable reconciliation operations.

Evidence: [RAMforge R10.16 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_16_COMPLETION_2026-12-11.md).
Running-session drain orchestration, automatic post-apply evaluation, refreshed
calibration and a two-hour soak remain incomplete; `forgeCORE` required no change.

## Runtime-maturation milestone (2026-12-11)

R10.15 tightened runtime identity and autonomy boundaries: every continuous
request now carries its configuration version, identity and policy version; a
conservative mutability inventory rejects all mid-session live transitions until
a safe session-transition contract exists; and a bounded feedback loop applies
evidence, quality, latency, cooldown and rollback-budget gates before optional
transactional adaptation. Registry snapshots gained six real child-process fault
windows, and per-request attribution was validated during an in-flight config
change.

Evidence: [RAMforge R10.15 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_15_MATURATION_2026-12-11.md).
Live mid-session mutation, automatic candidate generation, refreshed calibration
and a two-hour soak remain incomplete; `forgeCORE` required no change.

## Live-runtime milestone (2026-12-10)

R10.14 made the promoted configuration govern the live continuous scheduler: a
versioned runtime config is loaded per execution, overrides policy/active/
batch/prefill limits, is attributed to the execution report, and remains
immutable in flight while a newer version is applied for subsequent runs.
Operation-registry snapshots now retain multiple generations with previous-
generation fallback, and predictive stage-cost intervals have measured
chronological coverage (84.21% on 38 records) rather than dispersion claims
alone.

Evidence: [RAMforge R10.14 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_14_LIVE_RUNTIME_2026-12-10.md).
Shared native streaming/cancellation remains blocked; `forgeCORE` was reassessed
and left unchanged. Mid-session configuration mutation and multi-hour soak are
not claimed.

## Runtime consolidation milestone (2026-12-10)

RAMforge R10.10–R10.13 consolidated the adaptive runtime: multi-generation
snapshot persistence, output provenance, weighted prefill/decode scheduling,
crash-injected journal/manifest/compaction/lock transitions, measured stage
costs with robust median/MAD dispersion, atomic multi-parameter adaptation with
effective readback and verified rollback, a compacted operation-registry
snapshot with journal-tail replay, and durable streaming operation records.

The three repositories remain independent and are delivered separately:
`RAMforge` carries runtime/CLI/tests/docs; `forgeCORE` exposes safe
staging/batching primitives and remains unchanged in this milestone because no
verified shared asynchronous streaming or cancellation primitive was available
to add safely; this root repository carries the cross-project integration note.
The native pin `7fe450e19305b828c199d602c23a8337aaa1f03b` and its protected
patches are unchanged.

Evidence: [RAMforge R10.13 handoff](https://github.com/NeonMC23/RAMforge/blob/main/docs/handoff/R10_13_INTEGRATION_2026-12-10.md).
Known limits: shared native streaming remains blocked, cost uncertainty is
dispersion-based rather than calibrated, and the longest soak is 43 s, not
multi-hour.

## Latest milestone (2026-12-01)

RAMforge gained OS-level GPU and block-device inventory, sampled CPU/GPU/storage
telemetry with explicit unknown states, tier-aware residency planning, multi-GPU
option forwarding plus proportional planning, an advisory non-executable expert
residency policy, opt-in KV prefix reuse, and measured-cost adaptive speculative
K. The native pin and its 12 protected patch files are unchanged.

Hardware evidence on the current CachyOS host: Intel UHD iGPU and NVIDIA RTX
3050 are both detected, but neither is executable by the current build (no CUDA
runtime, no Vulkan backend). CPU validation includes 86% TTFT reduction from KV
prefix reuse and 2.5–2.8x 32B out-of-core generation with fixed K8, with a
documented negative result for speculation on a memory-resident 7B target. See
[RAMforge/docs/handoff/HARDWARE_ORCHESTRATION_2026-12-01.md](RAMforge/docs/handoff/HARDWARE_ORCHESTRATION_2026-12-01.md).

## GPU execution milestone (2026-12-01)

Real Vulkan and CUDA execution is now validated without modifying the pinned
native source. Vulkan exposes both the Intel UHD iGPU and the RTX 3050; CUDA
provides the fastest NVIDIA-only path. Qwen2.5-1.5B full offload reached
142 tok/s (CUDA) and 132 tok/s (Vulkan) versus 28.8 tok/s CPU; 7B reached
18.4–18.6 tok/s with 24 layers versus 5.6 tok/s CPU. A genuine Intel+NVIDIA
layer split works and is verified by per-layer readback, but is slower than
NVIDIA-only, so unweighted splits are now labelled capacity-only. See
[RAMforge/docs/handoff/GPU_HETEROGENEOUS_RUNTIME_2026-12-01.md](RAMforge/docs/handoff/GPU_HETEROGENEOUS_RUNTIME_2026-12-01.md).

## Native baseline

- llama.cpp/ggml `v0.5.0`
- commit `7fe450e19305b828c199d602c23a8337aaa1f03b`
- shared libraries: `native/build/bin`
- `FORGE_LLAMA_DIR` selects the native tree; see
  [forgeCORE/docs/NATIVE.md](forgeCORE/docs/NATIVE.md).

## Current architecture coverage (2026-10-25)

| Architecture | Legacy RAMforge executor | forgeCORE/libllama | Evidence |
|---|---|---|---|
| `llama` | yes | yes | SmolLM2-135M Q4_K_M |
| `qwen2` | yes | yes | Qwen2.5-1.5B Q4_0 |
| `gptneox` / `gpt_neox` | not-yet (explicit, actionable rejection) | yes | Pythia-70M-deduped Q8_0; native and independent NumPy parity; GPT-NeoX-20B Q4_K_M under an 8 GiB cgroup cap |
| `qwen3`, `qwen35`, `gemma`, `phi`, literal `mistral` | not-yet | not-yet | inspect/plan only |

`gptneox` execution must be requested explicitly with `--backend forgecore`; the
legacy path never falls back or approximates it. The 20B GPT-NeoX GGUF
(13,135,032,320 B file, 13,133,230,080 tensor bytes, SHA-256
`1a35c13535c26bb925a2379d9f021de67a0390124ffe2051aa94412002652d6d`) executed
under a hard 8 GiB cgroup v2 cap with `--enforce-ram --no-repack --no-prefetch`:
7.64 GiB of the 12.23 GiB mapping resident, 7,979 limit events, no OOM kill,
one greedy token ` Paris` in 7.72 s. The same run with prefetching took 16.94 s.
The opt-in no-prefetch mode avoids `MAP_POPULATE` via a documented native
patch; it is still OS demand paging, not a RAMforge per-layer staging engine.
The same patch adds model-scoped `llama_model_release_pages()` and RAMforge
`--release-mapping-pages`; on the 20B prefetch run it released 7.93 GiB to 0,
and decode still produced ` Paris`. It also adds exact tensor-to-mapping
metadata and `--inspect-layer`/`--release-layer`: Qwen2.5-1.5B layer 0
released 25.12 MiB with shared pages skipped, and the 20B layer 0 submitted
293.93 MiB but showed no RSS drop because those pages were already
nonresident under the 8 GiB cap. A two-model fixture test released only the
target mapping (`A 8192->0, B 8192->8192`).

RAMforge now has a graph-aware residency engine:
`--residency-policy off|observe|conservative|memory-bound|reuse-aware|active`,
a unified model-scoped memory ledger with provenance and reconciliation,
in-memory execution profiles, deterministic planning, admission, bounded
deduplicated staging, versioned JSON operation reports, and lifecycle guards.
It releases only after the context is dropped at a safe boundary; it has no
intra-decode eviction. Qwen2.5-1.5B at 1 GiB with active target 512M submitted
514.44 MiB and observed mapping RSS `855.68 -> 476.57 MiB` and process RSS
`1021.21 -> 642.10 MiB`; the soft target was still not met (observed 642.10
MiB), and cgroup peak remained 1 GiB. Observe mode performed no mutation.

The engine also has a native execution-quiescence contract. A context holds a
model-scoped shared lease from asynchronous graph submission until native
synchronization/destruction; page release takes a non-blocking exclusive
attempt and returns `Busy` while any context is in flight. forgeCORE exposes
model/context identity, execution generations, quiescence, and typed residency
errors. RAMforge binds those facts into its planner and resource-lifetime state
machine, and only marks resources release-eligible after the operation boundary
is observed quiescent. This is still between-operation physical page control,
not intra-decode eviction.

RAMforge also exposes an opt-in CPU node-dispatch observer through forgeCORE.
It emits one event from worker 0 before each non-empty, compute-enabled node,
with model/context/execution identity, node/op/source names, bounded storage,
and drop accounting. Native tensor metadata now includes model-generation-
scoped mapping identity and validated page ranges, and opt-in bounded Linux
`mincore()` sampling can run before dispatch. Dispatch and sampling are
observations only: not a tensor read, page fault, I/O, completion, residency
during execution, or release authorization. See
[RAMforge/docs/handoff/GRAPH_SAFETY.md](RAMforge/docs/handoff/GRAPH_SAFETY.md).

RAMforge also has a deterministic predictive staging layer over validated
profiles. Predictions are bounded by window/speculative budgets, admission, and
confidence thresholds; they never authorize release. Feedback history is
validated and atomic, and `ramforge simulate` provides a deterministic
simulation-only comparison. A five-arm, four-workload benchmark harness with
rotated order, page-fault/RSS/cgroup reporting, and an isolated-copy
controlled-cache mode found no mapping/RSS reduction and no universal speedup;
end-to-end timing includes prediction/staging/setup, and a 256 MiB cgroup run
showed lower TTFT but worse end-to-end latency on short workloads. Linux
`mincore()` observation now samples selected prefetch resources first, reports
partial selected/general coverage separately, and labels unknown pages. A safe
`POSIX_FADV_DONTNEED` experiment is applied only to an isolated model copy and
verified with `mincore`; warm, controlled, and preparation-failure states stay
distinct. Before-access residency remains unavailable, so eviction-before-use
and causal benefit stay unknown.
See [RAMforge/docs/handoff/PREDICTION.md](RAMforge/docs/handoff/PREDICTION.md)
and [RAMforge/docs/handoff/BENCHMARKS.md](RAMforge/docs/handoff/BENCHMARKS.md).

It also has an opt-in bounded scheduler graph trace and manifest,
bounded `MADV_WILLNEED` staging, and a capability report. Qwen trace with a
4096-event budget retained 958 requested/958 synchronized completions,
958 nodes/1,050 resources, known graph edges, and 1,050 graph-order last uses;
`intra_decode_safe=false`. A 128M staging request selected 95 tensors and
submitted 127.72 MiB, but mapping RSS remained `0 -> 0`; prefetch is a hint,
not residency. On SmolLM2-135M Q4_K_M at a 128 MiB soft target (4 greedy
tokens, CPU, 2 runs), memory-bound submitted 38,027,264 B and observed mapping
RSS `-38,027,264 B` and process RSS about `163.8 -> 127.5 MiB`; reuse-aware
used a complete 16,384-event profile, submitted 46,702,592 B, and observed
`171.8 -> 127.3 MiB`. Cgroup current did not move because it is whole-cgroup
accounting. Conservative selected nothing because every aligned tensor range
had shared page bytes. `conservative`, `memory-bound`, `reuse-aware`, JSON reports, bounded/validated
profile persistence (`--residency-profile-load`/`--residency-profile-save` and
`ramforge profile`), and the benchmark harness are documented in
[RAMforge/docs/handoff/MEMORY_ACCOUNTING.md](RAMforge/docs/handoff/MEMORY_ACCOUNTING.md),
[RAMforge/docs/handoff/GRAPH_SAFETY.md](RAMforge/docs/handoff/GRAPH_SAFETY.md),
and [RAMforge/docs/handoff/BENCHMARKS.md](RAMforge/docs/handoff/BENCHMARKS.md).
The 4G/1G/100M 20B cases were not run. See
[RAMforge/README.md](RAMforge/README.md#enforced-host-memory-budgets-cgroup-v2)
for the enforced matrix, performance, and limitations.

### Architecture-aware planning and release throughput (2026-11-21)

RAMforge now records dense/MoE architecture metadata from GGUF (layers, heads,
KV heads, context, expert counts, and a routed-expert fraction that is not a
complete active-parameter ratio). A versioned memory hierarchy separates host
RAM, cgroup budget, per-device memory, storage, file-backed mappings,
anonymous/process memory, KV estimate, compute/graph, backend buffers, and
staging; overlapping categories are never summed, and placement stays unknown
unless evidence exists. The local service exposes `architecture` and
`hierarchy` in addition to `capabilities` and `status`.

Release-build throughput on SmolLM2-135M Q4_K_M (256 context, 32 tokens, 5
runs + 1 warmup, CPU-only, warm/uncontrolled): balanced 8 threads 283.81 tok/s
(P25–P75 281.77–285.24), balanced 4 threads 267.65 (259.09–267.99),
maximum-performance 4 threads repacked 263.47, background 102.80. An
order-reversed session reproduced the 8-over-4 ordering; absolute rates vary
between sessions. Benchmark JSON now carries the resolved plan and exact
effective configuration.

A fresh 20B out-of-core run re-verified the existing paging path: 13.13 GB
GPT-NeoX-20B Q4_K_M under an 8 GiB cgroup with `--no-repack --no-prefetch`
produced one token, exit 0, 10.877 s wall, 9661 `max` events, and 0 OOM kills.
This is fit under reclaim, not throughput, and page release/prefetch remains OS
paging rather than tensor/layer streaming. No GPU backend was built or
validated. See
[RAMforge/docs/handoff/LARGE_MODEL_EXECUTION.md](RAMforge/docs/handoff/LARGE_MODEL_EXECUTION.md).

### CUDA execution validated (2026-11-21)

The reference RTX 3050 Laptop GPU (GA107M, SM 86, 4 GiB VRAM) now executes
models through a real CUDA-enabled native backend.

- Driver/NVML 620.70.06, CUDA toolkit 13.2.51, host compiler `g++-15`.
- Build: `native/build-cuda`; `libggml-cuda.so.0.25.1` contains SM 86 cubins
  and exports `ggml_backend_cuda_reg`.
- Runtime: `registered_backends()` returns CUDA (1 device) and CPU (1 device);
  CUDA0 reports 3,974,103,040 bytes total VRAM.
- Physical inference succeeded with CPU, hybrid, and full-GPU placement on
  SmolLM2-135M Q4_K_M (30 transformer layers).
- Native readback: 8 requested -> 8 effective (7 transformer + output); 31
  requested -> 31 effective (30 transformer + output). Upstream counts the
  output layer in `n_gpu_layers`.
- Release benchmark (32 generated tokens, same workload): CPU 240.70 tok/s,
  hybrid 289.13, full GPU 484.65. A reverse-order session measured 249.62 /
  309.53 / 488.89 and preserved the ordering.
- VRAM after warmup: about 178 MiB for full offload, 113 MiB for hybrid.
  Unload returns near baseline with about 12.6 MiB retained.
- GPU cancellation, repeated sessions, unload, and VRAM release were exercised.
- GPU load/placement failure is explicit; there is no silent CPU fallback.
- CPU execution remains functional with the CUDA build and with the CPU-only
  build. CPU plans explicitly pin the CPU device and allocate no CUDA buffer.
- Native GPU memory observability exposes per-buffer model/KV/compute totals,
  device total/free/used, sampling timestamps, and explicit unsupported
  counters. Full GPU: CUDA0 model 103,739,904 B, KV 5,898,240 B, compute
  50,921,472 B; hybrid: CUDA0 model 46,928,640 B, KV 1,376,256 B, compute
  50,921,472 B.
- Allocation/deallocation event counters, transfer bytes/duration, peak VRAM,
  process attribution, and synchronization duration remain unsupported.
- Observability sampling costs about 53 µs per snapshot.
- A conservative Qwen2.5-7B Q4_K_M hybrid run (12 layers, 256 context) loaded
  in 2.90 s and generated coherent tokens at 9.30 tok/s, with 2.02 GB of CUDA0
  model buffer, 2.66 GB CPU-mapped model, and 2.30 GB device used.
- Read-only tensor storage introspection identifies every model tensor's
  buffer, device, layer, quantization, file-backed state, and bytes. SmolLM2
  exposes 273 tensors in 2 model buffers; layer 0 is 2,596,608 bytes.
- Native staging primitives are implemented and physically validated:
  bounded pageable/pinned/device buffers, handle lifecycle, private CUDA
  stream, events, H2D/D2H transfers, counters, high-water bytes, and explicit
  release/double-release/busy failure behavior.
- Single-layer prototype: SmolLM2 layer 0, 2,596,608 bytes, byte-identical
  round trip (FNV-1a), H2D 6.53 GB/s, D2H 5.41 GB/s; buffers released and the
  model remained usable. **Inference did not consume the staged data.**
- Transfer matrix: pinned 2.6–183 MiB at roughly 4.7–5.4 GB/s, with 4–32 µs
  submission; 1,000 stats snapshots in 78.7 µs. Direct NVMe remains 1.3–1.8 GB/s.
- Graph-integrated multi-layer staged inference is validated: SmolLM2 layers
  0+1 are allocated independently in CUDA storage, filled through the staging
  engine, and substituted into graph weight sources before scheduler
  allocation. Evidence: 2 layers × 2,598,964 B, 18 substitutions per layer
  over warmup + measured graph, matching generated text, and exact budget
  accounting.
- Budget planning is deterministic and native-exact: per-layer CUDA bytes are
  queried before allocation, explicit layer sets are all-or-nothing, and auto
  selection may be partial. Effective budget = min(configured, observed free
  VRAM − safety margin), default margin 256 MiB. A 1M explicit request was
  rejected as a set before allocation; auto 10M accepted layers 0–3
  (10,126,160 B).
- Qwen2.5-7B auto with a 1G budget staged 7 layers (989,857,792 B, 24
  substitutions per layer), rejected 21 by budget, and generated coherent text
  at 4.40 tok/s with TTFT 329.2 ms.
- Same-session SmolLM2 comparison (32 tokens): CPU 225.34 tok/s, 2 staged
  layers 204.30, full GPU 483.15. Static multi-layer staging is architectural
  and correctness evidence, not a throughput win on this small model.
- Dynamic same-context residency is validated: `llama_context_invalidate_graph()`
  quiesces backend work, destroys cached graph nodes and substituted sources,
  and resets scheduler mappings before staged layers are evicted.
- Bounded allocation reuse is validated: evicted CUDA buffers enter a best-fit
  pool and are reused. SmolLM2 pipeline cycles held allocation count at 4 while
  reuse advanced 0→2→4→6→8; non-pipelined replacement stabilized at 3
  allocations with reuse 1,1,2,3.
- Pending double buffering and async batch transfers are validated. The active
  selection computes while a complete pending slot is filled on a private
  low-priority CUDA stream with start/completion events.
- Measured overlap: SmolLM2 transfer 0.94–1.31 ms hidden inside 70–78 ms compute;
  Qwen2.5-7B transfer 85–109 ms hidden inside 400–535 ms compute (100% of
  transfer).
- Corrupting a committed pending layer changed logits by 10.25 with 9
  substitutions, proving pipeline inference consumes the staged slot.
- No end-to-end win: Qwen overlapped 892.3 ms vs synchronized-batch 860.4 ms
  over three cycles; concurrent DMA slowed compute by about the hidden transfer
  time. Pipeline mode is experimental and not the default.
- Host staging is optimized: direct positional reads into pinned memory, exact
  GGUF range coalescing, cached tensor mappings and a bounded pinned pool.
- Qwen four-layer host preparation: 276 ms by pageable copy, 190 ms direct
  per-tensor, 178 ms direct coalesced; read time 137→70 ms; 48 tensors → 2 groups.
- Async file-to-pinned reads overlap generation. Five-cycle order-controlled
  Qwen medians: 728.4/758.2 ms synchronous vs 691.4/687.2 ms async (~7% lower).
- Split GGUF direct reads were byte-verified against model tensor reads for two
  shard files, and layers 20–23 generated coherent text.
- Bounded multi-request storage reads are implemented with configurable
  concurrency and outstanding-byte limits. Coalesced c=1 remains best
  (59.9 ms) versus 61.0/83.5 ms at c=2/4; per-tensor c=4 improves that path but
  does not beat coalesced.
- Predictive next-selection prefetch is accounted explicitly: three SmolLM2
  cycles committed 15,040,512 B with zero waste; abort records wasted bytes and
  hit-rate impact.
- `io_uring` was evaluated and rejected: runtime libraries/sysctl exist, headers
  are absent, and coalesced pread already saturates the warm-cache workload.
- Partial residency is validated: shared active layers keep their device
  allocations, only new layers are read/transferred, and obsolete layers are
  removed atomically. Qwen `[0,1,2,3] → [2,3,4,5]` read/transferred 280/298 MB
  instead of 560/578 MB, preserved 280 MB, and reduced transition median from
  ~82–88 ms to ~42–44 ms. Removal-only transitions transfer zero bytes.
- A bounded VRAM standby cache makes repeated alternating transitions
  zero-read: Qwen `[0..3] ↔ [2..5]` reads/transfers 280 MB on the first
  transition, then 0 bytes and completes in 0.2–1.2 ms while promoting two
  layers. Transition prediction supports repeat/alternating/constant-shift
  patterns with a horizon of one pending selection.
- Profile thread defaults now use physical cores. Qwen staged five-run medians:
  6.200/5.753 tok/s at 6 physical threads vs 3.965/2.104 at 12 logical threads.
- CUPTI activity tracing is available through `forgeCORE/tools`; graph-replay
  kernel timestamps are incomplete, while graph-disabled attribution shows about
  60% kernel occupancy.
- Decision: **PARTIAL RESIDENCY + STANDBY VALIDATED — REPEATED TRANSITIONS
  ZERO-READ — PHYSICAL-CORE THREAD DEFAULT IMPROVES STAGED TPS**. See
  [RAMforge/docs/handoff/STAGING_ARCHITECTURE.md](RAMforge/docs/handoff/STAGING_ARCHITECTURE.md).

CPU/GPU greedy text can diverge after the shared prefix due to quantized
accumulation order. Transfer volume, transfer time, GPU utilization, MoE, and
tensor/layer streaming were not instrumented or implemented. Details:
[RAMforge/docs/handoff/GPU_ENVIRONMENT.md](RAMforge/docs/handoff/GPU_ENVIRONMENT.md)
and [RAMforge/docs/handoff/BENCHMARKS.md](RAMforge/docs/handoff/BENCHMARKS.md).

## Current validation entry points

```sh
cd forgeCORE
FORGE_LLAMA_DIR="$PWD/../native" cargo test --workspace --locked

# CUDA build
export FORGE_LLAMA_DIR="$PWD/../native"
export FORGE_LLAMA_BUILD_DIR=build-cuda
export LD_LIBRARY_PATH="$FORGE_LLAMA_DIR/build-cuda/bin"
cargo test --workspace --locked
FORGE_GPTNEOX_MODEL=/path/to/pythia-70m.Q8_0.gguf \
  cargo test -p forge-core --test gptneox_execution --locked -- --ignored --nocapture

cd ../RAMforge
scripts/test.sh --workspace --locked
scripts/smoke-real-models.sh --no-build
RAMFORGE_GPTNEOX_MODEL=/path/to/pythia-70m.Q8_0.gguf \
  scripts/smoke-real-models.sh --no-build --include-gptneox --matrix

# enforced host-memory path (cgroup v2 delegation required)
target/release/ramforge run /path/to/qwen2.5-1.5b.gguf \
  --ram 512M --enforce-ram --ctx 256 --no-repack \
  --prompt "The capital of France is" --max-tokens 1 \
  --temperature 0 --backend forgecore --memory-report --profile
cargo test -p ramforge-runtime --test cgroup_enforcement --locked -- --ignored --nocapture
cargo test -p ramforge-cli --test enforce_ram --locked -- --ignored --nocapture
```

The smoke runner executes the two real models in `models/` sequentially, each
in a separate process, and writes commands, exit status, RSS, GPU state, model
hashes, and output to a temporary evidence directory. It never modifies the
model files. See
[RAMforge/README.md](RAMforge/README.md#real-model-smoke-validation) for the
latest measured matrix.

Current state and limitations are recorded in
[forgeCORE/docs/PROJECT_STATE.md](forgeCORE/docs/PROJECT_STATE.md) and
[RAMforge/docs/handoff/PROJECT_STATE.md](RAMforge/docs/handoff/PROJECT_STATE.md).
