# RAMforge ecosystem migration verification — 2026-12-16

Post-migration verification record.

## Final repository state

| Repo | GitHub URL | Local remote `origin` | Branch/HEAD | Working tree |
|---|---|---|---|---|
| RAMforge Studio | https://github.com/NeonMC23/RAMforge-Studio | `git@github.com:NeonMC23/RAMforge-Studio.git` | `main` / `367ebe1` + this verification commit | clean |
| RAMforge | https://github.com/NeonMC23/RAMforge | `git@github.com:NeonMC23/RAMforge.git` | `main` / `6f7d46d` | clean |
| forgeCORE | https://github.com/NeonMC23/forgeCORE | `git@github.com:NeonMC23/forgeCORE.git` | `main` / `f78b690` | clean |

Pre-existing remote tags/releases preserved: RAMforge tags `alpha-0.1.0`
(`bbb85e2`) and `alpha-0.6.3` (`641fd40`) and both alpha pre-releases remain.

## GitHub identity and metadata

- Renamed `NeonMC23/forge` → `NeonMC23/RAMforge-Studio` via GitHub API (ADMIN
  permission verified before action).
- Old web URL `https://github.com/NeonMC23/forge` returns HTTP 301 to
  `https://github.com/NeonMC23/RAMforge-Studio`; old HTTPS Git URL resolves the
  repository (redirect preserved); `gh api repos/NeonMC23/forge` resolves to the
  new full name.
- Descriptions and topics updated on all three repositories; default branch
  remains `main`; visibility remains public; no repository archived/deleted; no
  Actions workflows or branch protection existed before or after; permissions
  unchanged (`ADMIN`).
- GitHub CLI authenticated as `NeonMC23`; pushes used the configured GitHub
  HTTPS credential helper while keeping SSH URLs in every `origin` remote (the
  local SSH key is passphrase-protected with no active ssh-agent in this shell).

## Commits pushed

- RAMforge Studio: `3cc8ad8` "Reposition root repository as RAMforge Studio
  foundation"; `367ebe1` "Decouple Studio from nested RAMforge and forgeCORE
  snapshots"; this verification record follow-up.
- RAMforge: `6f7d46d` "Clarify RAMforge runtime product role in the ecosystem".
- forgeCORE: `f78b690` "Clarify forgeCORE foundational native abstraction role".
- RAMforge/forgeCORE README commits contain documentation-only changes; no
  runtime/native source, dependency pin, lockfile or roadmap changes.
- All pushes were fast-forward (no force-push); local `origin/main` and GitHub
  branch heads match local `HEAD` in all three repositories.

## Preservation verification

- Pre-migration root dirty/untracked inventory: 366 individual paths (112
  collapsed porcelain entries), all nested `RAMforge/` snapshot entries.
- Backup: `/tmp/opencode/forge-audit-pre/root-dirty-files.tar.gz` (366 files);
  Git bundles for all refs of all three repositories in
  `/tmp/opencode/forge-audit-pre/bundles/`.
- Post-migration comparison: 366/366 backed-up files present and byte-identical.
- Pre-edit RAMforge worktree checksum manifest (705 files): only
  `RAMforge/README.md` changed (intentional ecosystem-role clarification).
- Studio snapshot decoupling: 281 tracked snapshot paths removed from Studio
  index; 0 remain tracked; all nested working files remain on disk; old commits
  retain them in Git history; nested repositories have clean worktrees and intact
  histories.
- No destructive Git commands (`reset --hard`, `clean`, stash, force-push) or
  file deletions were used.

## Checks executed

- RAMforge `cargo check --workspace --locked`: exit 0 (2 pre-existing unused
  optional dependency manifest warnings in `ramforge-core`).
- RAMforge `sh scripts/test.sh --workspace --locked`: exit 0.
- forgeCORE `cargo check --workspace --locked`: exit 0.
- forgeCORE `cargo test --workspace --locked`: exit 0.
- Documentation relative/HTTP link scan across changed files: 44 links checked,
  0 missing relative targets.
- Published GitHub URLs checked: 11/11 returned HTTP 200; raw GitHub READMEs
  contain the new Studio/RAMforge/forgeCORE role content.

## Remaining notes

- No GitHub permission blocker was encountered; rename and metadata updates
  succeeded.
- Local SSH push authentication from this shell requires unlocking the
  passphrase-protected key or loading it into ssh-agent; remotes are correctly
  configured for SSH and pushes were verified through the available GitHub
  credential helper.
- Studio product implementation remains future work per the roadmap; this
  migration completes only the repository/organization foundation.
