# RAMforge ecosystem workflow

This workspace is the local root for the three independent repositories of the
RAMforge ecosystem:

- `/home/neon/Documents/CODE LOCAL/forge` → **RAMforge Studio**
  (`NeonMC23/RAMforge-Studio`, formerly `NeonMC23/forge`)
- `RAMforge/` → **RAMforge** (`NeonMC23/RAMforge`)
- `forgeCORE/` → **forgeCORE** (`NeonMC23/forgeCORE`)

The repositories are nested checkouts but have independent Git histories.

```text
RAMforge Studio  →  RAMforge  →  forgeCORE  →  llama.cpp/ggml  →  hardware
```

Studio orchestrates tools and backends; it must not become a dependency of the
runtime repositories. RAMforge consumes forgeCORE through its pinned
`forge-core` dependency; forgeCORE owns safe native abstraction and must not
depend on RAMforge or Studio.

## Source and Git boundary

- Always identify the correct repository root (`git -C <path> ...`) before
  running Git commands; the root repository does not own files inside the
  nested checkouts.
- Studio does not track `RAMforge/`, `forgeCORE/`, `models/`, `logs/`, `native/`
  or build outputs. Do not add nested repository snapshots back to Studio.
- Preserve manifests, lockfiles, tests, documentation, fixtures, configuration,
  scripts and source assets unless a task explicitly authorizes a change.
- Do not change dependency pins, lockfiles, native versions, model fixtures or
  project behavior as incidental cleanup. The protected llama.cpp/ggml pin and
  resident patch remain untouched by ecosystem/repository work.
- Local engineering changes, builds, tests and logical local commits are
  permitted. Pushes to GitHub require explicit user approval for that push.
  Never force-push, rebase shared history, reset hard, clean, stash, or run
  destructive checkout operations.
- Do not perform broad formatting rewrites, large native rebuilds, or unrelated
  refactors incidentally.

## Ownership and dependency boundary

- **RAMforge Studio** owns UI, model engineering workflow orchestration, model
  catalogue/projects, evaluation and experiment tracking, pipeline/plugin
  framework, dataset/checkpoint management, and backend/tool adapters.
- **RAMforge** owns the runtime product: inference orchestration and
  supervision, memory/resource/device management, model lifecycle, official CLI,
  runtime benchmarks/reliability/operational tooling, and stable integration
  interfaces.
- **forgeCORE** owns safe Rust abstractions over native FFI, native handles,
  ABI/layout, model/context/batch/graph interfaces, and backend/device/buffer
  primitives.
- **llama.cpp/ggml** owns GGUF/native model loading, architectures,
  quantization, kernels and graph execution.

Keep Legacy RAMforge execution available until forgeCORE parity and replacement
requirements have been demonstrated. Never silently fall back between backends.

## Change and validation rules

- Preserve every pre-existing modification, untracked file, branch and tag.
- After each change, report exactly which files changed and why, the checks that
  were run and their real outcomes, unresolved risks, and commands the user may
  choose to run manually.
- Do not claim compilation, tests, Clippy, native integration, commit, or push
  success unless actually performed.
- Native dependencies and build outputs remain external to Studio unless a task
  explicitly establishes otherwise; do not delete or rebuild them incidentally.
