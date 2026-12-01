# Project Handoff

## 2026-12-01T17:26:45-05:00 — Team rules and fork setup

### Project state

- Fork `emmanuelID-cmd/excalidraw` (of `excalidraw/excalidraw`); local clone `C:\Users\Github\excalidraw` (moved out of OneDrive; the old OneDrive copy still exists and will be deleted once Manny says so).
- Team: Manny (`emmanuelID-cmd`, admin), Ivaylo (`IvayloNanev`), Shawn (`Shawn-Bi`), Michelle (`Michelle-Sainsbury`).
- Branches: `master` and `developer` both at `30a4c631a` (upstream "chore(repo): Move to pnpm (#12655)", merged upstream 2026-12-01). `manny's-feature-branch` exists locally only.
- Tooling: upstream moved from Yarn to pnpm on 2026-12-01; the fork is synced to it (fast-forward). pnpm 11.28.12, Node >=22.13 (Node 26 verified).
- Remotes: `origin` = fork; `upstream` = `excalidraw/excalidraw` with push URL set to `DISABLE`; local `master` tracks `upstream/master`.
- Branch protection:
  - `developer`: locked (read-only; PRs can be opened but not merged; no force-push or deletion).
  - `master`: requires a PR; no force-push or deletion; admin bypass on.

### Completed

- Added `TEAM-RULES.md` (team rules; the maintainers' contributing guide takes precedence), `PROJECT-HANDOFF.md` and `TEAM-REFERENCE.md` on `developer` as a one-time direct push that Manny approved (rule setup, no PR).
- Synced `master` and `developer` to upstream `30a4c631a` (fast-forward, Manny approved).
- Switched local tooling from Yarn to pnpm.

### Validation

- `pnpm install --frozen-lockfile`: success, no lockfile change.
- `pnpm test:typecheck`: passes.
- `TEAM-RULES.md` formatted with the repo's Prettier.

### Open / deferred

- Maintainers\* identity (assumed to be the upstream Excalidraw developers, NOT verified) must be verified before ANY PR, whether into `developer` or upstream.
- No merges into `developer` until that is settled; no upstream PRs yet.
- Lane branch names for Ivaylo, Shawn and Michelle (each person chooses their own).
- Delete the old OneDrive clone once Manny approves.

### Resume point

1. After this push, fast-forward `manny's-feature-branch` to `developer`.
2. Verify who the maintainers\* are.
3. Teammates set up their remotes as described in `TEAM-RULES.md`.
