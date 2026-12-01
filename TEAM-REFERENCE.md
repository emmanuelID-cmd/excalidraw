# Team Reference

Shared handoff log for the `emmanuelID-cmd/excalidraw` fork. Team rules: `TEAM-RULES.md`. Detailed summaries: `PROJECT-HANDOFF.md`.

Team: Manny (`emmanuelID-cmd`), Ivaylo (`IvayloNanev`), Shawn (`Shawn-Bi`), Michelle (`Michelle-Sainsbury`).

# Handoffs prepared for push

## 2026-12-01T17:26:45-05:00

Summary file: PROJECT-HANDOFF.md

- **Destination:** `origin/developer` (one-time direct push approved by Manny for rule setup; no PR).
- **Remote baseline:** `origin/developer` at `30a4c631a` (= `origin/master` = `upstream/master`).
- **Authors in this push:**
  - Manny (`emmanuelID-cmd`): added `TEAM-RULES.md`, `PROJECT-HANDOFF.md`, `TEAM-REFERENCE.md`.
  - Ivaylo, Shawn, Michelle: no commits in this push.
- **Baseline note:** before this push, `master` and `developer` were fast-forwarded to upstream `30a4c631a` ("chore(repo): Move to pnpm (#12655)", an upstream commit, not team work). The project now uses **pnpm 11.28.12** and **Node >=22.13**; Yarn is no longer used.
- **Affected files:** `TEAM-RULES.md`, `PROJECT-HANDOFF.md`, `TEAM-REFERENCE.md` (new; documentation only).
- **Validation:** `pnpm install --frozen-lockfile` succeeds; `pnpm test:typecheck` passes; the files pass the repo's Prettier check.
- **What teammates need next:**
  1. Read `TEAM-RULES.md`.
  2. Re-clone outside OneDrive (or `git pull`), install pnpm 11.28.12, and run `pnpm install --frozen-lockfile`.
  3. Set up remotes (with the `upstream` push lock) per `TEAM-RULES.md`.
  4. Choose a lane branch name.
  5. Do not merge anything into `developer`.

### Checklist

- Done: `TEAM-RULES.md` added to `developer`.
- Done: `master` and `developer` synced to upstream `30a4c631a` (pnpm).
- Done: branch protection (`developer` locked; `master` requires a PR).
- Not completed: verify who the maintainers\* are (required before any PR).
- Not completed: lane branch names for Ivaylo, Shawn and Michelle.
- Not completed: fast-forward `manny's-feature-branch` to `developer` (after this push).
