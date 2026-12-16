# RAMforge ecosystem audit — 2026-12-16

Read-only pre-migration inventory. Activity note: during the initial audit a
separate prior session committed two RAMforge commits (`ce343a6` and `b251f30`)
at 18:55 local time; no process remained active in the workspace afterward. All
inventory below reflects the resulting state, and the prior historical baseline
commit `fd9053e` is an ancestor of current HEAD. No destructive operation was
performed.

## 1. Local repositories

| Repo | Local path | Branch / HEAD | Working tree | Tags | Remote (origin) |
|---|---|---|---|---|---|
| RAMforge Studio (root Forge) | `/home/neon/Documents/CODE LOCAL/forge` | `main` `3e84431c785a654f5d02589731a8349a8f6e1412` | 112 collapsed porcelain entries / 366 individual entries (`-uall`: 18 modified, 348 untracked), all under `RAMforge/` snapshot paths; 0 elsewhere | none | `git@github.com:NeonMC23/forge.git` (renamed to `NeonMC23/RAMforge-Studio`) |
| RAMforge | `/home/neon/Documents/CODE LOCAL/forge/RAMforge` | `main` `b251f3006d5393e0b3a1e3dc323cd55f7a2da99d` | clean | `alpha-0.1.0` (`bbb85e2`), `alpha-0.6.3` (`641fd40`) | `git@github.com:NeonMC23/RAMforge.git` |
| forgeCORE | `/home/neon/Documents/CODE LOCAL/forge/forgeCORE` | `main` `a58f8d73481cde3aff0ea6e000ee1df695db17f5` | clean | none | `git@github.com:NeonMC23/forgeCORE.git` |

Branches/worktrees: each repository has only local `main`, `origin/main`,
`origin/HEAD -> origin/main`, and one worktree at its path. No other branches or
worktrees.

Historical baseline reconciliation:
- RAMforge baseline `fd9053e...` was clean; current `b251f30...` is its
  descendant (57 commits ahead including prior-session `ce343a6` and `b251f30`).
- forgeCORE baseline `a58f8d7...` matches current HEAD (clean; 4 local commits
  ahead of old tracking ref, now present on GitHub).
- Root Forge baseline `3e84431...` matches current HEAD; pre-existing dirty
  work approximated 111 collapsed entries and is fully preserved.

## 2. Root dirty/untracked inventory and preservation

All root dirty/untracked paths were nested `RAMforge/` snapshot entries (the
root repo tracked copies of RAMforge and forgeCORE files). There were no
root-only user edits outside `RAMforge/`.

Preservation actions before edits:
- Full refs saved and Git bundles created for all refs:
  `/tmp/opencode/forge-audit-pre/bundles/{root,RAMforge,forgeCORE}.bundle`
  (316 MB, 29 MB, 576 KB).
- Full dirty/untracked file set archived to
  `/tmp/opencode/forge-audit-pre/root-dirty-files.tar.gz` (7.3 MB, 366 paths).
- RAMforge worktree checksums captured in
  `/tmp/opencode/forge-audit-pre/ramforge-worktree.sha256` (705 files).
- No `git reset --hard`, `git clean`, destructive checkout, stash, force-push
  or file deletion was used.

Migration treatment: the root Studio repository removes the stale nested
snapshot copies from its tracked index (`RAMforge/` and `forgeCORE/`) and
ignores them; all working files stay on disk unchanged, and earlier commits
retain the historical snapshots. Nested RAMforge/forgeCORE repositories remain
the authoritative histories. Pre-existing dirty paths remain byte-identical
(verified after migration; see final verification report).

## 3. GitHub metadata (pre-migration)

| Field | `NeonMC23/forge` | `NeonMC23/RAMforge` | `NeonMC23/forgeCORE` |
|---|---|---|---|
| Visibility | public | public | public |
| Owner / viewer permission | NeonMC23 / ADMIN | NeonMC23 / ADMIN | NeonMC23 / ADMIN |
| Default branch | `main` | `main` | `main` |
| Remote branch SHA | `3e84431` | `b251f30` | `a58f8d7` |
| Description | "Environment for both RAMforge and forgeCORE repositories to local-host AI models with the complete workflow." | "RAMforge is a local inference runtime designed to run AI models that may be significantly larger than the available RAM or VRAM by treating RAM, VRAM, and storage as a hierarchical memory system." | "Thin, high-performance Rust abstraction over upstream llama.cpp/ggml — the middle of RAMforge → ForgeCore → llama.cpp/ggml → hardware." |
| Topics | ai, forgecore, inference, llama-cpp, local-ai, local-llm, ram-limiter, ramforge, streaming-ai | ai, inference, inference-engine, inference-runtime, local, local-ai, local-llm, rust | ai, gguf, inference, llama-cpp, llm, local-ai, local-llm, ramforge |
| Branches | main | main | main |
| Tags | none | alpha-0.1.0, alpha-0.6.3 | none |
| Releases | none | 0.6.3-alpha-pre-release, 0.1.0-alpha-pre-release | none |
| Actions workflows | 0 | 0 | 0 |
| Branch protection | none | none | none |
| Hooks | 0 | 0 | 0 |
| Collaborators | (only owner/admin; API list permission) | NeonMC23 (admin) | NeonMC23 (admin) |
| License | Apache-2.0 | Apache-2.0 | MIT |
| Created | 2026-10-09 | 2026-08-22 | 2026-09-24 |

GitHub CLI authenticated as `NeonMC23` with `repo`, `read:org`, `gist` scopes
and ADMIN permission on all three repositories. Repo rename was not blocked by
permissions. SSH key is passphrase-protected without an active agent in this
shell (SSH `ls-remote` failed local authentication); pushes can use the
configured GitHub HTTPS credential helper while keeping SSH remote URLs.

Name availability: `NeonMC23/RAMforge-Studio` was not present in the owner's
repository list and was available for rename.

## 4. Content and responsibility overlap

- Root tracked: 291 files = RAMforge snapshot 169 + forgeCORE snapshot 112 +
  `.gitignore`, `LICENSE`, `README.md`, `WORKFLOW.md`, 6 `models/` metadata files.
- Root README was a RAMforge runtime milestone changelog; WORKFLOW described a
  two-project workspace snapshot.
- RAMforge `Cargo.toml` / `Cargo.lock` consumes
  `forge-core = { git = "https://github.com/NeonMC23/forgeCORE.git", rev = "631cbae" }`.
  This pin was not changed.
- RAMforge owns `ramforge-core` (GGUF/memory primitives), `ramforge-runtime`
  (planning/orchestration/InferenceService/stdio service/intelligence/ops) and
  `ramforge-cli` (`ramforge` CLI plus runtime diagnostics TUI).
- forgeCORE owns `forge-core`, `forge-staging`, `forge-sys`; native llama.cpp
  pin remains `7fe450e19305b828c199d602c23a8337aaa1f03b` and protected
  `patches/llama-model-residency.patch` unchanged.
- No unique Studio implementation existed; foundation is documentation/boundary
  establishment, not code movement.

## 5. Target structure

- **RAMforge Studio** (renamed from root Forge): ecosystem/Studio docs, future
  GUI/TUI, workflow/pipeline/plugin/model-engineering orchestration, adapters,
  experiments/datasets/checkpoints. No runtime or forgeCORE source.
- **RAMforge**: unchanged runtime implementation/roadmap; README clarifies main
  runtime product role and links to Studio/forgeCORE.
- **forgeCORE**: unchanged native abstraction; README clarifies foundational
  independent role and links to RAMforge/Studio.
- Dependency chain: Studio → RAMforge → forgeCORE → llama.cpp/ggml.
- GitHub: rename root repo to `RAMforge-Studio`; update descriptions/topics;
  update local origin URL; preserve redirects; no deletion/archival.
