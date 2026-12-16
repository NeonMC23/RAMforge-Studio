# RAMforge Studio architecture foundation

Status: foundation design only, 2026-12-16. No Studio product framework or
runtime implementation is introduced by this document.

## Purpose

RAMforge Studio is the future model-engineering environment of the RAMforge
ecosystem. It orchestrates specialized tools/backends and exposes local model
workflows without owning inference execution. Its direction is:

```text
RAMforge Studio  →  RAMforge  →  forgeCORE  →  llama.cpp/ggml  →  hardware
```

The architecture follows five principles:

1. **Orchestrate, do not reimplement.** Runtime memory management, KV/residency,
   native execution and model loading stay in RAMforge/forgeCORE.
2. **Stable integration surfaces.** Studio talks to RAMforge through documented
   versioned interfaces/adapters; internal runtime types are not Studio's API.
3. **Backend-agnostic core.** RAMforge is the primary backend, but Studio models
   a backend adapter contract so additional backends can be added later.
4. **Plugin-first specialized tooling.** Quantization, conversion, fine-tuning,
   evaluation, abliteration, distillation and similar workflows are external
   tools/pipelines behind explicit adapters, not coupled into Studio core.
5. **Local-first provenance.** Model files, datasets, checkpoints, runs and
   metrics are local artifacts with explicit manifests and reproducible inputs.

## Logical layers

```text
┌─────────────────────────────────────────────────────────────┐
│ Presentation: future GUI, TUI, CLI/automation entry points  │
├─────────────────────────────────────────────────────────────┤
│ Studio application services                                 │
│ projects · model catalogue · job queue · experiment tracker │
│ pipeline engine · artifact/dataset/checkpoint store         │
│ plugin host · policy/permissions                            │
├──────────────────────────────┬──────────────────────────────┤
│ Backend adapters             │ Tool plugins / pipelines     │
│ RAMforge adapter (primary)   │ quantization/format/eval/    │
│ future backend adapters      │ fine-tune/transform/...      │
└──────────────────────────────┴──────────────────────────────┘
                              │
                    RAMforge stable interfaces
                    (CLI JSON / stdio JSON-lines / future API)
```

### 1. Presentation boundary

Future GUI and TUI are clients of Studio application services, not of raw
runtime internals. A headless/automation entry point should remain possible so
pipelines and scripts can use the same Studio services. No GUI/TUI framework is
chosen in this foundation phase.

### 2. Studio application services

- **Project/workspace model:** roots, conventions, local manifests and
  reproducible configuration.
- **Model catalogue:** discover local GGUF/model artifacts, store metadata and
  fingerprints, compare artifacts and associate evaluation results.
- **Job/queue and experiment tracker:** bounded jobs, status, logs, artifacts,
  metrics and provenance records.
- **Pipeline engine:** runs explicit ordered steps composed from tool/backend
  adapters with declared inputs/outputs and failure semantics.
- **Artifact/dataset/checkpoint store:** local path/manifest management without
  taking ownership of user files or duplicating large binaries in Git.
- **Plugin host:** discovers plugin manifests, validates capabilities and
  isolates failures.
- **Evaluation service:** orchestrates prompts, datasets, graders/metrics and
  comparison reports through backend/tool adapters.

No storage framework is mandated yet. Start with plain files/manifests and add a
local database only when scale/concurrency requirements are demonstrated.

### 3. Backend adapter boundary

A backend adapter describes capabilities and operations Studio needs:

- capabilities/device summary and runtime status;
- model inspection/planning metadata;
- load/unload/session and streaming generation;
- benchmark/calibration/adaptive-plan operations;
- structured error and cancellation semantics;
- version/provenance reporting.

`RamforgeBackend` is the first adapter and maps to RAMforge's official CLI JSON
outputs and `ramforge serve --stdio` JSON-lines contract. Future backends
implement the same adapter interface without RAMforge or forgeCORE knowing about
Studio.

### 4. Tool plugin and external pipeline boundary

Studio should orchestrate rather than embed specialized engines. Model
engineering tools (quantization, conversion, evaluation, fine-tuning,
abliteration, distillation) integrate as:

- **process plugins:** an external executable/script with a declarative manifest
  and stdin/stdout or file-based protocol;
- **pipeline steps:** declarative input/output bindings over local artifact
  paths and manifests;
- **later optional library plugins:** only if process isolation is insufficient
  and the ABI/versioning story is concrete.

Plugins must declare inputs, outputs, capability/version requirements, errors and
optional resource hints. Studio must never silently claim unsupported tool
support or silently substitute a different backend/tool.

## Responsibility matrix

| Capability | Studio | RAMforge | forgeCORE |
|---|---|---|---|
| GUI/TUI model engineering | Owns | No | No |
| Model discovery/catalogue/comparison workflows | Owns | Provides inspection facts/runtime | Provides native metadata primitives |
| Pipelines, experiments, datasets/checkpoints | Owns | No | No |
| Quantization/fine-tune/transform/distill tool orchestration | Owns orchestration | No | No |
| Runtime inference orchestration and supervision | Consumes | Owns | No |
| Memory/residency/scheduling/KV policy | Displays/orchestrates | Owns | No |
| Native model/context/batch/graph/device abstraction | No direct access | Consumes | Owns |
| llama.cpp/ggml execution and kernels | No | No direct access | Wraps pinned native |

## Extension points (future)

1. **Backend adapter registry** — RAMforge first; additional backends opt-in.
2. **Tool plugin manifests** — executable discovery, capability declarations,
   artifact schemas.
3. **Pipeline step types** — backend call, external tool, evaluator, transform,
   dataset/checkpoint operation.
4. **Evaluators/metrics** — deterministic or stochastic scoring definitions
   with explicit provenance.
5. **Model/tool artifact schemas** — versioned JSON manifests.
6. **Presentation clients** — TUI and GUI consuming the same service layer.

## Deliberate foundation-phase decisions

- No Rust/TS/Python framework, database or IPC stack selected yet; the first
  product milestone should choose the minimum stack justified by the headless
  workflow prototype.
- No runtime code is moved or duplicated into Studio.
- No Studio dependency is added to RAMforge/forgeCORE.
- Existing RAMforge `ramforge-tui` remains a runtime diagnostics/operations TUI
  owned by RAMforge; Studio TUI will be a separate application layer that may
  borrow interaction ideas without moving runtime code.
