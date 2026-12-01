# Team Rules

Team rules for our fork of Excalidraw (`emmanuelID-cmd/excalidraw`, forked from `excalidraw/excalidraw`).

## Order of precedence

These rules only add to the maintainers' rules; they never override them. When rules conflict, follow this order:

1. The maintainers' contributing guide: <https://plus.excalidraw.com/docs/sdk/contributing> and <https://plus.excalidraw.com/docs/sdk/development> (in-repo copies: `dev-docs/docs/introduction/contributing.mdx`, `development.mdx`, `get-started.mdx`)
2. This repo's own `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, and `packages/excalidraw/locales/README.md`
3. This file (`TEAM-RULES.md`)
4. The external AGENTS workflow (its PR rule does not apply here)

If upstream changes any of the files in 1–2, upstream wins and this file must be updated.

## Team

| Name | GitHub login | Role on the fork | Lane branch |
| --- | --- | --- | --- |
| Manny | `emmanuelID-cmd` | Admin | `manny's-feature-branch` |
| Ivaylo | `IvayloNanev` | Write | To be chosen by him |
| Shawn | `Shawn-Bi` | Write | To be chosen by her |
| Michelle | `Michelle-Sainsbury` | Write | To be chosen by her |

## Maintainers\*

\*Assumed to be the upstream Excalidraw developers, not Pursuit staff. **This is not verified yet.** Before any PR is opened, the team must confirm who the maintainers are.

## Pull request and merge rules

- **PRs into `developer` may be opened, but nobody merges** until the maintainers\* question is settled.
- **No PRs to upstream (`excalidraw/excalidraw`) yet.** Only after the maintainers\* are confirmed. When one is allowed, the maintainers' contributing guide applies in full, and only a maintainer merges or closes it.
- Do not push directly to `master` or `developer`.

### Enforced on GitHub (branch protection)

| Branch | Protection |
| --- | --- |
| `developer` | **Locked (read-only).** PRs can be opened but not merged. No force-push, no deletion. |
| `master` | PR required to change it. No force-push, no deletion. Admin can bypass (only for team-approved syncs from upstream). |

## Branch flow

```text
upstream/master  (excalidraw/excalidraw — read-only for us)
master           (our fork; local master tracks upstream/master)
└─ developer     (team integration branch; holds the team files)
   ├─ manny's-feature-branch
   ├─ <Ivaylo's lane>
   ├─ <Shawn's lane>
   └─ <Michelle's lane>
```

- Each teammate keeps one persistent lane branch, created from the latest `developer`. Create an extra task branch only when work needs isolation, and record its owner and target.
- Before starting, fetch and confirm your branch and `developer` are clean.
- Never rebase, force-push, reset, or delete someone else's branch. Ask before deleting any branch.
- Syncing our fork's `master` (and `developer`) with upstream requires team approval each time, and must be a fast-forward. Last sync: upstream `30a4c631a` (the pnpm migration), 2026-12-01.
- The branch name `manny's-feature-branch` contains an apostrophe; always quote it in shell commands: `git switch "manny's-feature-branch"`.

## Watch upstream before each work session

Upstream changes fast (it moved from Yarn to pnpm on 2026-12-01, PR #12655, open since 2026-11-17). Before starting work:

```bash
git fetch upstream
git log --oneline master..upstream/master          # new upstream commits
gh pr list -R excalidraw/excalidraw --search "chore(repo) OR build in:title"   # tooling changes in progress
```

If a tooling, build, or instruction-file change is new or pending, tell the team before continuing.

## Team files stay out of upstream PRs

- `TEAM-RULES.md`, `TEAM-REFERENCE.md`, and `PROJECT-HANDOFF.md` live on `developer` (and lanes cut from it) only.
- Any future upstream PR must come from a **clean branch cut from `upstream/master`**, containing only the change being contributed. Never open an upstream PR from `developer` or a lane branch.

## Remotes (each teammate sets this up once)

```bash
git remote add upstream https://github.com/excalidraw/excalidraw.git
git fetch upstream
git branch --set-upstream-to=upstream/master master
git remote set-url --push upstream DISABLE   # safety lock: Git refuses any push to upstream
```

Check with `git remote -v`: `upstream` must show `DISABLE (push)`.

## Commits and pushes

- Ask before staging, committing, or pushing.
- Commit subject: semantic prefix with a scope, e.g. `feat(editor): add shape snapping`.
- Commit body sections: `What changed`, `Why`, `Collaboration`, `Boundaries`, `Validation`.
- The repo's pre-commit hook (`.husky/pre-commit`) is commented out, so nothing checks your commit automatically. Run the checks below yourself.
- Before each authorized push, in this order:
  1. Append a dated entry to `PROJECT-HANDOFF.md` (project state, work done, validation, open items, resume point).
  2. Add a dated entry to `TEAM-REFERENCE.md` under `# Handoffs prepared for push`, newest first, starting with `Summary file: PROJECT-HANDOFF.md`. Record each commit author's activity (verified from Git history), the remote baseline, affected files, validation, and a `Done` / `Not completed` checklist.

## Contribution rules from the maintainers' guide

- **Issues first:** for major changes, open an issue to discuss before starting.
- **Roadmap items:** check the roadmap (<https://github.com/orgs/excalidraw/projects/3>); new contributors should start with _Easy_ tasks. Comment on the issue and wait for a maintainer to assign it before starting.
- **PR title** must start with a semantic prefix: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. The repo's CI (`semantic-pr-title.yml`) also **requires a scope**: `app`, `editor`, `packages/excalidraw`, `packages/utils`, `docker`, or `repo`.
- **Tests:** add a test for every bug fix to prevent regressions; tests are highly recommended for new features.
- **Manual testing:** always test changes by hand. Upstream PRs get a staging preview; in the fork, test locally with `pnpm start` (<http://localhost:3000>), in more than one browser for larger features.
- **CI checks:** PRs run `lint.yml` (`pnpm test:other`, `test:code`, `test:typecheck`), `test-coverage-pr.yml`, and `semantic-pr-title.yml`. On upstream, some checks (`lint`, `test`) show "Expected — Waiting for status to be reported" until a maintainer approves them; that is normal.
- **Translations:** only through Crowdin (<https://crowdin.com/project/excalidraw>). Never edit `packages/excalidraw/locales/*.json` (except `en.json`) directly. To request a new language, open an issue first; languages appear in the app at 85% completion.

## Local setup

- Node.js **`>=22.13.0`** (CI uses 22.x; Node 26 verified).
- pnpm **`11.28.12`** (pinned in `package.json`). The docs say `corepack enable`; if your Node has no Corepack (Node 25+), use `npm install -g pnpm@11.28.12`.
- **Do not use Yarn or npm** for project dependencies. Use `pnpm install --frozen-lockfile` so `pnpm-lock.yaml` never changes unless a change is approved.
- pnpm only runs install scripts for packages listed under `allowBuilds` in `pnpm-workspace.yaml`. Do not add to that list without team approval.
- Keep the clone **outside OneDrive** (e.g. `C:\Users\Github\excalidraw`); `node_modules` is too large to sync.
- `pnpm install`, then `pnpm start` to run the app at <http://localhost:3000>.
- Live collaboration locally requires the separate collab server (<https://github.com/excalidraw/excalidraw-room>); only set it up if a task needs it.

## Before asking for review

```bash
pnpm test:typecheck   # TypeScript
pnpm test:update      # tests (updates snapshots); CLAUDE.md: run before committing
pnpm test:code        # ESLint
pnpm test:other       # Prettier formatting check
pnpm fix              # auto-fix formatting and lint
```

Note: the maintainers' docs call `test:code` the Prettier check, but `package.json` runs ESLint for `test:code` and Prettier for `test:other`. Follow `package.json`; it is what CI runs.

## Code conventions (from the repo's own guides)

- Editor features go in `packages/*`; app-only features go in `excalidraw-app/`.
- Internal packages depend on each other via `workspace:*`. **A package can't import itself by name: use relative imports inside a package** (`CLAUDE.md`).
- For DOM/browser APIs, use `app.ownerDocument` / `app.ownerWindow` instead of globals (`AGENTS.md`).
- When overriding properties of a type, prefer `Merge<Base, Overrides>` from `@excalidraw/common/utility-types` (`AGENTS.md`).
- TypeScript for all new code, functional React components with hooks, PascalCase components/types, camelCase functions, ALL_CAPS constants (`.github/copilot-instructions.md`).

## Safety

- Never read, copy, or commit secret values. Do not add real credentials to any `.env*` file.
