# RAMforge Studio foundation audit

Date: 2026-12-16. Scope: existing root Forge repository/workspace content and
reusable assets for the future Studio.

## Finding

Before this reorganization, the root repository (`NeonMC23/forge`) was a
"shared development workspace snapshot" whose working tree tracked copies of
RAMforge (169 tracked paths) and forgeCORE (112 tracked paths) plus a workspace
README, WORKFLOW and LICENSE. It did not contain independent Studio source code.
Its README was a chronological RAMforge milestone changelog, and its tracked
nested copies had diverged from the active nested repositories.

There is therefore no existing Studio codebase to preserve or extend directly.
The useful materials are runtime/CLI/TUI capabilities in RAMforge, the native
abstraction in forgeCORE, the ecosystem workflow rules, and historical evidence.

## Reusable existing components (audited, not moved)

| Component | Location | Reuse decision |
|---|---|---|
| RAMforge official CLI with many `--json` commands | RAMforge `crates/ramforge-cli` | Primary first integration surface via adapter; remains owned by RAMforge |
| Local JSON-lines `serve --stdio` service over `InferenceService` | RAMforge `crates/ramforge-runtime/src/service_server.rs` | Transport-independent service pattern and local process integration for Studio; remains owned by RAMforge |
| Runtime planning/inspection/benchmark/calibration/adaptive APIs | RAMforge `crates/ramforge-runtime`, `crates/ramforge-core` | Exposed through RAMforge interfaces; Studio must not copy internals |
| `ramforge-tui` runtime diagnostics/operations TUI (~6.4k lines) | RAMforge `crates/ramforge-cli/src/tui` | Runtime operations tooling stays in RAMforge; Studio TUI is a future separate application layer and may reuse design ideas only |
| Runtime tests/fixtures/scripts and handoff docs | RAMforge repo | Stay in RAMforge; preserve roadmap/milestones unchanged |
| Safe llama.cpp/ggml abstraction, model/context/device primitives | forgeCORE | Independent foundation; consumed only by RAMforge, not directly by Studio |
| Workspace workflow/preservation policy | root `WORKFLOW.md` | Adapted into Studio/ecosystem workflow with three-repo boundaries |
| Historical workspace changelog | old root README | Archived in `docs/archive/WORKSPACE_README_PRE_STUDIO.md` and Git history; not an active roadmap |

## Components identified as historical/obsolete for Studio ownership

- Root-tracked `RAMforge/` and `forgeCORE/` snapshot copies: stale duplicates of
  independent repositories, not Studio source. They are removed from Studio's
  tracked index (working files remain untouched on disk, nested repos preserved,
  and old commits keep the snapshots in history) and ignored by Studio.
- Old root README milestone changelog: replaced by Studio README, archived for
  reference; RAMforge's own README/docs/roadmap remain authoritative for runtime
  milestones.
- Root `WORKFLOW.md` two-project workspace instructions: superseded by the
  three-repository Studio workflow.
- Local untracked `logs/`, `models/`, `native/`, `target/` data: local-only,
  ignored; never committed to Studio.

Nothing was deleted from disk. No historical branches/tags/repositories were
removed.

## Architectural boundaries established

- Studio owns presentation, workflow/services, pipelines, plugin host, model
  catalogue, experiments, datasets/checkpoints and adapters.
- RAMforge owns runtime orchestration, memory/device management, inference,
  supervision, CLI, runtime benchmarks and stable integration interfaces.
- forgeCORE owns native safe abstraction and primitives.
- llama.cpp/ggml remains external under forgeCORE.
- Studio's first backend adapter targets RAMforge's CLI JSON outputs and
  `serve --stdio`; a future versioned local daemon/API is deferred until
  justified.

## Framework and implementation decision

No GUI/TUI/plugin/backend framework or database was introduced. The foundation
is documentation + repository boundaries only. Future stack selection belongs
to M1/M3/M6 after concrete requirements. No source code was moved merely to
reshape the repository tree.
