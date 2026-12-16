# RAMforge Studio

RAMforge Studio is the future model-engineering environment for the RAMforge
ecosystem. It is intended to orchestrate local model discovery, evaluation,
optimization, transformation and experimentation workflows while keeping the
inference runtime in its own independent repository.

**Status:** architectural foundation only (2026-12-16). This repository contains
the Studio repository identity, boundaries, integration contract, audit and
phased roadmap. No GUI, TUI, quantization engine, fine-tuning engine or other
Studio product feature has been implemented here yet.

## Ecosystem

The ecosystem is split into three independently maintained GitHub repositories:

| Repository | Role | GitHub |
|---|---|---|
| **RAMforge Studio** (this repository) | Future model-engineering environment; orchestrates tools and runtime backends | <https://github.com/NeonMC23/RAMforge-Studio> |
| **RAMforge** | Main runtime product; inference orchestration, memory/device management, model execution, CLI and stable integration interfaces | <https://github.com/NeonMC23/RAMforge> |
| **forgeCORE** | Independent foundational native abstraction over llama.cpp/ggml | <https://github.com/NeonMC23/forgeCORE> |

Dependency direction is strictly:

```text
RAMforge Studio  →  RAMforge  →  forgeCORE  →  llama.cpp/ggml  →  hardware
```

RAMforge Studio must consume RAMforge through stable interfaces and must never
become a dependency of RAMforge or forgeCORE. Studio orchestrates specialized
tools and backends; it does not reimplement RAMforge's runtime. forgeCORE keeps
its own Git history and architecture, and llama.cpp/ggml and its protected pin
remain untouched by Studio.

The previous `NeonMC23/forge` GitHub repository was renamed to
`NeonMC23/RAMforge-Studio`; GitHub's redirect preserves historical links where
supported. Local Git remotes were updated to the new SSH URL.

## What belongs in RAMforge Studio

- GUI and TUI for model-engineering workflows.
- Local model discovery, cataloguing, comparison and project/workspace state.
- Evaluation, benchmarking orchestration and experiment tracking.
- Orchestration of external quantization, conversion, fine-tuning, abliteration,
  distillation and model-transformation tools.
- Dataset and checkpoint management.
- Pipeline and experiment orchestration.
- Plugin and extension ecosystem for tools, evaluators, dataset sources and
  backend adapters.
- Agentic workflows and local coding assistance built on top of the above.
- Additional backend adapters beyond RAMforge where justified.

## What does not belong in RAMforge Studio

- Runtime inference kernels, memory accounting, residency, scheduling, KV-cache
  management or supervision owned by RAMforge.
- Direct llama.cpp/ggml FFI or native handle ownership owned by forgeCORE.
- Duplicated copies of RAMforge or forgeCORE source trees.
- A replacement for llama.cpp or for the RAMforge runtime.

## Repository layout and local workspace

The working directory `/home/neon/Documents/CODE LOCAL/forge` is the Studio
repository root. Independent local clones of the other repositories may exist
alongside it (typically `RAMforge/` and `forgeCORE/`), but Studio does not track
them: nested repositories are separate source-of-truth checkouts and are ignored
by Studio. Runtime data such as `models/`, `logs/`, `native/` and `target/`
remains local and ignored.

Historically this repository was a workspace snapshot that tracked copies of
RAMforge and forgeCORE. Those snapshots remain in Git history and the original
workspace README is preserved in
[`docs/archive/WORKSPACE_README_PRE_STUDIO.md`](docs/archive/WORKSPACE_README_PRE_STUDIO.md);
HEAD no longer owns either project's source. See
[`docs/studio/FOUNDATION_AUDIT.md`](docs/studio/FOUNDATION_AUDIT.md) for the
migration decision and preservation record.

## Foundation documentation

- [`docs/ECOSYSTEM.md`](docs/ECOSYSTEM.md) — canonical ecosystem architecture,
  repository ownership and integration rules.
- [`docs/studio/ARCHITECTURE.md`](docs/studio/ARCHITECTURE.md) — Studio
  architectural boundaries, logical components, plugin and backend extension
  points.
- [`docs/studio/INTEGRATION_CONTRACT.md`](docs/studio/INTEGRATION_CONTRACT.md)
  — current RAMforge interfaces and the realistic staged API strategy.
- [`docs/studio/ROADMAP.md`](docs/studio/ROADMAP.md) — phased Studio roadmap.
- [`docs/studio/FOUNDATION_AUDIT.md`](docs/studio/FOUNDATION_AUDIT.md) — audit
  of reusable existing code and retained historical components.
- [`docs/audit/2026-12-16_ECOSYSTEM_AUDIT.md`](docs/audit/2026-12-16_ECOSYSTEM_AUDIT.md)
  — pre-migration inventory and repository audit.
- [`docs/audit/2026-12-16_MIGRATION_VERIFICATION.md`](docs/audit/2026-12-16_MIGRATION_VERIFICATION.md)
  — post-migration preservation, parity and check results.
- [`WORKFLOW.md`](WORKFLOW.md) — local multi-repository engineering workflow.

## Integration direction

Studio's first backend adapter will target RAMforge's documented CLI JSON
outputs and its local JSON-lines service (`ramforge serve --stdio`). A future
local daemon/API for long-lived sessions and structured streaming will be
introduced only when the required contract is defined and justified. The CLI is
an interface, not Studio's only integration mechanism. See the
[integration contract](docs/studio/INTEGRATION_CONTRACT.md).

## Foundation-phase non-goals

- No runtime rewrite, inference feature campaign or forgeCORE change.
- No completed GUI/TUI, quantization, fine-tuning, distillation or abliteration
  product implementation.
- No new application framework or heavy dependency stack selected prematurely.
- No deletion of historical repositories, branches, tags or preservation copies.
