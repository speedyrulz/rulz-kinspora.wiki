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

A development run keeps its data apart from an installed copy. Its settings go in `%APPDATA%\RulZ Ancestry (dev)`, and the trees you create go in `Documents\RulZ Ancestry (dev)` unless you pick another folder.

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

- **Unit tests** sit beside the code as `*.test.ts` and run under plain Node.js, including the database tests. To run one folder or file, pass its path: `pnpm test packages/db`. There are 206.
- **The main process is unit-tested too.** `apps/desktop/src/main/session.ts` and `handlers.ts` do not import Electron, so their tests run under plain Node.js. The handler tests send a set of malformed calls and confirm each is refused with the `invalid` code. They also confirm that every function of the contract has a handler.
- **The 10,000-person test** in `packages/db` loads a large tree and compares the time for the first half with the second half. It fails when writes get slower as the tree grows, whatever the speed of the machine.
- **End-to-end tests** are in `apps/desktop/e2e`. There are 17. Playwright launches the real app with a temporary profile folder, and trees made during a test go inside that folder, so tests never touch real user data. The same tests run against the production build and against the packaged app, which catches packaging mistakes such as a missing native binary.
- **The folder picker is replaced in end-to-end tests.** Playwright cannot drive a Windows system dialog. `answerFolderPicker` in `apps/desktop/e2e/fixtures.ts` swaps the dialog for a function that returns a chosen folder. The real dialog is therefore not covered by a test; check it by hand when you change how folders are picked.
- **Find elements by `data-testid`.** The screens set a `data-testid` on every control the tests use. Add one when you add a control.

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
- **The user interface never touches Node.js.** A feature that needs files, the database or the network adds a named function to `apps/desktop/src/shared/ipc.ts` and a handler in the main process. See [Architecture](Architecture#the-contract-between-the-page-and-the-main-process).
- **Adding a function to the contract takes three edits.** Declare it in the `RulzApi` type in `ipc.ts`, add its name to `API_METHODS` in the same file, and add a handler with a `zod` schema for its arguments in `apps/desktop/src/main/handlers.ts`. The type check fails until all three agree. The preload script needs no edit.
- **The page imports types from `ipc.ts`, not from `packages/db`.** The database package uses Node.js, which the sandboxed page cannot load. `packages/core` is safe to import in the page.
- **Every change to a tree can be undone.** Code changes a tree only through `Tree.transact` in `packages/db`. Database triggers record each changed row and reject a write made any other way.
- **An edit the user sees as one action is one undo step.** When a screen action changes several records, wrap the whole of it in one `Tree.transact` call with a label the Undo button can show, as `packages/db/src/actions.ts` does.
- **No state changes directly inside a React effect.** The lint rules refuse a `setState` call made synchronously in an effect. Load data in a promise callback, as `App.tsx` does.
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
