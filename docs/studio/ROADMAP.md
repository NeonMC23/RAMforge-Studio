# RAMforge Studio roadmap

Status: foundation roadmap, 2026-12-16. Phases are ordered by demonstrated
utility; no phase implements runtime inference.

## M0 — Repository foundation (current, complete after this reorganization)

Deliverables:
- Studio repository identity/description/topics and old `NeonMC23/forge`
  rename with GitHub redirect.
- Clean three-repository dependency map and boundaries.
- Studio architecture, integration strategy, code-reuse audit and preservation
  record.
- Nested RAMforge/forgeCORE snapshots decoupled from Studio HEAD while
  preserving all working files and Git history.

Exit criteria: all three repositories have correct identities, remotes,
documentation and no duplicated source ownership; pre-existing work is intact.

## M1 — Headless Studio core and RAMforge adapter

Deliverables:
- Minimal project/workspace manifest format (versioned JSON) and artifact paths.
- Model catalog/discovery over local GGUF files using RAMforge inspection facts.
- `RamforgeBackend` adapter over `ramforge --json` plus `serve --stdio`.
- Job/experiment record with logs, artifacts, provenance and explicit errors.
- Headless CLI/entry point for: discover models, inspect/plan, run a generation
  or benchmark, record/evaluate a small run, compare two runs.

Exit criteria: works on small local fixture models, reproducible on another
machine, handles cancellation/errors explicitly, no runtime code duplicated.

## M2 — Evaluation and experiment tracking

Deliverables:
- Versioned dataset/prompt-set manifests and deterministic eval runner.
- Metric/evaluator plugin interface with built-in exact-match/basic metrics.
- Experiment store with run manifests, artifact hashes and comparison reports.
- Baseline/comparison workflow across models or runtime configurations.

Exit criteria: reproducible evaluation report; missing/failed runs are explicit,
no fabricated scores.

## M3 — TUI for Studio workflows

Deliverables:
- Terminal UI over Studio services: project/model browser, inspection/plan
  view, job queue/progress, run/eval results and comparison.
- No direct dependence on RAMforge internals; uses adapter/service layer.
- Basic keyboard/accessibility and non-interactive fallback behavior.

Exit criteria: end-to-end local model discovery → eval → comparison in TUI with
tests for state logic; RAMforge's runtime TUI remains owned by RAMforge.

## M4 — Pipeline engine and process plugin system

Deliverables:
- Declarative pipeline manifests with typed step inputs/outputs and failure
  semantics.
- Process-plugin manifest/discovery and capability validation.
- Built-in steps for backend calls, external commands, dataset selection and
  artifact transforms.
- Bounded concurrency, logging, cancellation and artifact provenance.

Exit criteria: an external toy tool plugin runs reproducibly in a pipeline;
bad plugin manifests/unsupported capabilities fail clearly.

## M5 — Model-engineering tool adapters

Add integrations incrementally as external tools, never reimplemented engines:
- conversion/quantization adapters (e.g. llama.cpp quantization tools) with
  output validation and model registry update;
- model transformation/abliteration adapters with explicit input/output
  manifests and provenance;
- fine-tuning/distillation orchestration adapters with external trainer jobs,
  dataset/checkpoint tracking and evaluation linkage;
- comparison reports across original/transformed artifacts.

Exit criteria: each adapter declares prerequisites, supports dry-run/plan,
records exact tool/version/parameters, validates outputs and never hides failure.

## M6 — GUI and agentic workflows

Deliverables:
- GUI client over Studio application services (layout/stack chosen based on M1–M4
  concrete needs; avoid premature framework lock-in).
- Workflow builder/runner views for pipelines, experiments and comparisons.
- Local coding/agentic workflow integration as a plugin/orchestrator with
  explicit tool permissions, sandbox boundaries and audit logs.
- Additional backend adapters if a concrete non-RAMforge backend is required.

Exit criteria: GUI and headless services share one service layer; agentic actions
are permissioned, observable and cancellable; no runtime responsibilities move
into Studio.

## Cross-cutting acceptance criteria

- Every run records model/tool/backend versions and parameters.
- Unsupported operations fail explicitly; no silent backend/tool fallback.
- Large models/datasets/checkpoints remain local artifacts, not Git content.
- Integration contracts are versioned and tested.
- RAMforge remains the primary runtime backend and forgeCORE remains its
  independent native foundation.
