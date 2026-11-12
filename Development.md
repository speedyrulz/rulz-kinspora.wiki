# Development

## Requirements

- Windows 10 or 11, 64-bit
- [Node.js](https://nodejs.org) 24 or newer
- [pnpm](https://pnpm.io) 12. Running `corepack enable` once makes Node.js use the version pinned in `package.json`

No compiler or Visual Studio build tools are needed: the one native dependency ships prebuilt.

## First run

```bash
git clone https://github.com/speedyrulz/rulz-ancestry.git
cd rulz-ancestry
pnpm install
pnpm dev
```

`pnpm dev` opens the app with hot reload. The first launch downloads the Electron runtime, which takes a little longer.

## Commands

Run these from the repository root.

| Command | What it does |
| --- | --- |
| `pnpm dev` | Run the app with hot reload |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm typecheck` | TypeScript check for every package |
| `pnpm lint` | ESLint |
| `pnpm format` | Format every file with Prettier |
| `pnpm format:check` | Check formatting without changing files |
| `pnpm build` | Production build into `apps/desktop/out` |
| `pnpm test:e2e` | End-to-end tests against the production build. Run `pnpm build` first |
| `pnpm package` | Build the installer into `apps/desktop/release` |
| `pnpm test:e2e:packaged` | End-to-end tests against the packaged app. Run `pnpm package` first |

## Tests

- **Unit tests** sit beside the code as `*.test.ts` and run under plain Node.js, including the database tests. To run one folder or file, pass its path: `pnpm test packages/db`.
- **The 10,000-person test** in `packages/db` loads a large tree and compares the time for the first half with the second half. It fails when writes get slower as the tree grows, whatever the speed of the machine.
- **End-to-end tests** are in `apps/desktop/e2e`. Playwright launches the real app with a temporary profile folder, so tests never touch real user data. The same tests run against the production build and against the packaged app, which catches packaging mistakes such as a missing native binary.

## Continuous integration

[`.github/workflows/ci.yml`](https://github.com/speedyrulz/rulz-ancestry/blob/main/.github/workflows/ci.yml) runs on every push to `main` and on every pull request, on a Windows runner. In order:

1. `pnpm install --frozen-lockfile`
2. Format check, lint, type check, unit tests
3. Production build, then end-to-end tests against it
4. Installer build, then end-to-end tests against the packaged app
5. Upload of the installer as a workflow artifact, kept for 7 days

A full run takes about four minutes.

## Conventions

- **Strict TypeScript.** `strict`, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` are on.
- **No scraping.** A new data source needs a manifest stating its tier, limits and terms URL before any code calls it. See [Data Sources](Data-Sources).
- **The user interface never touches Node.js.** A feature that needs files, the database or the network adds a named function to `apps/desktop/src/shared/ipc.ts` and a handler in the main process. See [Architecture](Architecture).
- **Every change to a tree can be undone.** Code changes a tree only through `Tree.transact` in `packages/db`. Database triggers record each changed row and reject a write made any other way.
- **Schema changes are migrations.** A change to the tree database is a new numbered file in `packages/db/src/schema`. A migration that has shipped is never edited.
- **SQL parameters.** Use named parameters (`@name`) when a value is needed twice in a statement; `better-sqlite3` does not bind `?1` by position. Write one statement per case, not one statement that tests two nullable columns, which makes SQLite scan every row.
- **Dependencies.** pnpm holds back packages published in the last few days. If an install asks to exempt a brand-new version, widen the version range so an older release is used instead. pnpm also refuses dependency install scripts unless `pnpm-workspace.yaml` allows them.
- **Versions pinned on purpose:** Electron (exact version) and TypeScript (6.0.x).

## Keeping this wiki current

The wiki is updated after every push or merge to `main`: a new entry at the top of the [Changelog](Changelog), plus edits to any page the change makes out of date.

The repository carries a [Claude Code](https://claude.com/claude-code) hook that prompts for this. [`.claude/settings.json`](https://github.com/speedyrulz/rulz-ancestry/blob/main/.claude/settings.json) runs [`.claude/hooks/wiki-reminder.cjs`](https://github.com/speedyrulz/rulz-ancestry/blob/main/.claude/hooks/wiki-reminder.cjs) after each shell command of a Claude Code session in the project. When the command was `git push` or `gh pr merge`, the script reminds the session to update the wiki. It stays silent for dry runs and for pushes of the wiki itself.

The hook only sees commands that a Claude Code session runs. A push from your own terminal, or a pull request merged on github.com, does not trigger it, so update the wiki by hand in those cases:

```bash
git clone https://github.com/speedyrulz/rulz-ancestry.wiki.git
```

Edit the pages, commit, and push to the `master` branch.
