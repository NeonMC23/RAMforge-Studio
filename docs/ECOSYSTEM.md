# RAMforge ecosystem architecture

Status: canonical ecosystem map, established 2026-12-16.

## Dependency direction

```text
RAMforge Studio  →  RAMforge  →  forgeCORE  →  llama.cpp/ggml  →  hardware
```

- Studio consumes RAMforge through stable interfaces.
- RAMforge owns runtime responsibilities and consumes forgeCORE through its
  pinned `forge-core` Cargo dependency.
- forgeCORE owns low-level safe native abstraction over llama.cpp/ggml.
- There is no reverse dependency from RAMforge or forgeCORE into Studio.
- RAMforge must not acquire direct llama.cpp/ggml FFI or `forge-sys`
  dependencies.

The dependency pin in `RAMforge/Cargo.toml` (and its lockfile) is unchanged by
this ecosystem reorganization. The protected llama.cpp/ggml revision and
`patches/llama-model-residency.patch` in forgeCORE are also unchanged.

## Repositories and ownership

| Repository | GitHub URL | Local checkout under workspace | Owns |
|---|---|---|---|
| RAMforge Studio | <https://github.com/NeonMC23/RAMforge-Studio> | root (`forge/`) | GUI/TUI, model discovery and comparison, model-engineering workflow orchestration, evaluation/experiment tracking, datasets/checkpoints, pipelines, plugins, backend adapters, agentic workflows |
| RAMforge | <https://github.com/NeonMC23/RAMforge> | `forge/RAMforge/` | Runtime, inference orchestration and supervision, memory/resource/device management, model execution and lifecycle, official CLI, stable integration interfaces/API, runtime benchmarks, reliability and operational tooling |
| forgeCORE | <https://github.com/NeonMC23/forgeCORE> | `forge/forgeCORE/` | Safe Rust abstraction over llama.cpp, native execution interfaces and context management, device/resource primitives, low-level capabilities required by RAMforge |

`llama.cpp/ggml` remains an external native dependency managed by forgeCORE, not
a repository owned by Studio.

## Boundaries

### RAMforge owns runtime truth

RAMforge is the main runtime product and source of truth for local inference:
plans, memory accounting, residency/cache/eviction policy, scheduling,
prefetch/placement, KV and context intelligence, calibration, supervision,
runtime diagnostics and its CLI (`ramforge` / `ramforge-tui`). Existing runtime
implementation and roadmap (including completed R10.17/R10.18 milestones) are
preserved unchanged by the repository reorganization.

### forgeCORE owns native truth

forgeCORE opens ggml backends, manages tensors/graphs/models/contexts/batches,
exposes tokenizer/sampler/KV/state primitives and device capability facts. It
does not own RAMforge policy or Studio workflows.

### RAMforge Studio owns orchestration of model engineering

Studio is a model-engineering environment, not an inference runtime. It may
launch, supervise, compare and record RAMforge runs and external tool runs; it
must not copy runtime internals or call llama.cpp directly. Backends and tools
are reached through adapters/plugins so additional backends can be added later
without changing runtime repositories.

## Existing integration surfaces

Current verified surfaces in RAMforge:

1. **Official CLI** (`ramforge`): inspection/planning, adaptive plans,
   recommendation, calibration, benchmarks, runtime status, KV/context,
   residency, supervisor/soak, and many `--json` outputs.
2. **Local JSON-lines service** (`ramforge serve --stdio`): transport-independent
   core over `InferenceService` with `capabilities`, `status`, `memory`,
   `architecture`, `hierarchy`, `load`, `session`, `generate`, `cancel`,
   `unload` commands and streamed token/done/error events. It is intentionally a
   local-process transport, not a network server.
3. **Rust crates** (`ramforge-core`, `ramforge-runtime`, `ramforge-cli`):
   public library types and re-exports for runtime planning, `InferenceService`,
   profiling/calibration and operational primitives.

The current surface has no stable long-lived network daemon or published API
versioning guarantee. Studio therefore starts with explicit versioned adapter
contracts and probes the available surfaces rather than assuming an API that
does not exist. See [studio/INTEGRATION_CONTRACT.md](studio/INTEGRATION_CONTRACT.md).

## Cross-repository rules

- Each repository has one responsibility and its own Git history; no subtree
  copies of one project inside another.
- Cross-references use full GitHub URLs so they remain valid from any clone.
- Historical `NeonMC23/forge` URLs redirect to `NeonMC23/RAMforge-Studio` on
  GitHub where redirects are supported; new documentation uses the new name.
- Do not delete or archive any ecosystem repository, branch or tag.
- Changes to integration contracts must be additive/versioned where possible,
  and runtime behavior changes belong in RAMforge, not Studio.
