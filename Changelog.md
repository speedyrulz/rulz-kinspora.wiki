# Changelog

Newest first. An entry is added after every push or merge to `main`.

## 2026-11-11

### Tree screens (Phase 1b)

Commit [`50c8a6b`](https://github.com/speedyrulz/rulz-ancestry/commit/50c8a6b). The [CI run](https://github.com/speedyrulz/rulz-ancestry/actions/runs/43142681710) passed.

The app can now be used to build a family tree. Before this change the window only showed a system check.

Screens, in `apps/desktop/src/renderer`:

- Added a start screen: create a tree by name, open a tree folder, or reopen one from a list of recent trees. The tree that was open when the app quit reopens at the next start.
- Added a tree screen: a list of everyone by surname, a search box that finds people by any of their names, and a page for one person.
- The person page shows and edits sex, living or deceased, names, events, parents, brothers and sisters, partners and children. Relatives are links to their own pages.
- The form for adding a person shows how each date was read before it is saved. A relative can be a new person or someone already in the tree.
- Added undo and redo buttons that name the step, plus Ctrl+Z and Ctrl+Y. An edit that touches several records, such as "Add father", is one step.

Backups:

- A tree is backed up when it is closed and when the app quits, if it changed since the last backup. A backup can also be made on request.
- Backups go into a `backups` folder inside the tree folder. Each one is checked before it is kept.
- The app keeps the ten newest backups, plus the last one of each month for six months.
- A backup can be restored from a dialog. The app backs up the present state first, so a restore can be reversed.

Main process, in `apps/desktop/src/main` and `apps/desktop/src/shared`:

- The contract between the page and the main process grew from 1 function to 33. Each function checks its arguments before anything runs.
- The page can create a tree only in the default folder or a folder the user picked, and open only a recent tree or a folder the user picked.
- Added `app.db` tables for settings and the recent-tree list. A damaged `app.db` is now set aside and recreated instead of stopping the app from starting.

Packages:

- `packages/db` gained tree creation with safe folder names, backup and restore, relationship edits that count as one undo step, and the query behind the person page.
- **Behaviour change from part 1a:** deleting or unlinking a person now also removes a family left with one person and no events of its own. Part 1a removed only a family with nobody in it.
- `packages/core` gained functions that describe a date in words and format a life span such as "1850–1921".

Tests:

- Unit tests went from 103 to 206 and now cover the main process. End-to-end tests went from 8 to 17.
- The end-to-end tests cannot drive the Windows folder picker, so they replace it with a stand-in. The real picker is not covered by a test.

Not done in part 1b: a tree cannot be renamed, moved or deleted inside the app; there are no charts yet; GEDCOM import and export is part 1c. The full list is under [Phase 1b outcome](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md#phase-1b-outcome) in the plan.

Wiki pages updated with this change: [Home](Home), [Roadmap](Roadmap), [Architecture](Architecture) and [Development](Development).

### Tree database layer (Phase 1a) and the AI assistant plan

Commit [`b7eef42`](https://github.com/speedyrulz/rulz-ancestry/commit/b7eef42). The [CI run](https://github.com/speedyrulz/rulz-ancestry/actions/runs/43135989232) passed.

Tree database layer, in `packages/db` and `packages/core`:

- Added a migration runner and schema version 1: people, names, families, children, events, a change log and a search index.
- Added typed functions to create, edit, delete and list people, names, families and events. A person cannot be made their own ancestor.
- Added undo and redo. Database triggers record every changed row, and they reject a write to a tree table made outside `Tree.transact`.
- Added search of your own tree by name, ignoring case and accents.
- Added `parseDate()`, which reads GEDCOM 5.5.1 and 7.0 dates and common English forms, and stores the typed text plus a day-number range.
- Changed `newId()` to count within a millisecond, so ids sort in the order they were made.
- The app's system check now builds a tree in memory at start-up and adds, finds, undoes and redoes a person. The window shows "Family tree engine: Ready (schema version 1)".
- Unit tests went from 21 to 103 and end-to-end tests from 7 to 8. One test loads 10,000 people and fails if writes get slower as the tree grows.
- The app window still cannot create or edit a tree. That is part 1b.

Plan:

- Added an optional AI assistant as Phase 4b: Claude plans searches and proposes record matches, and the user confirms or rejects each one. It is off by default.
- Anthropic does not allow an app to offer its own Claude sign-in, so the plan connects in other ways. Decided build order: a connector for the user's own Claude app first, then the user's own API key. Starting the user's own Claude Code from this app is built only if Anthropic confirms it is permitted.
- Added the project owner's tasks for this feature to `docs/ACCESS.md`.

Wiki pages updated with this change: [Home](Home), [Roadmap](Roadmap), [Architecture](Architecture), [Data Sources](Data-Sources) and [Development](Development).

### Wiki reminder hook and project records

Commit [`48f53b5`](https://github.com/speedyrulz/rulz-ancestry/commit/48f53b5). The [CI run](https://github.com/speedyrulz/rulz-ancestry/actions/runs/43129878475) passed.

- Added a Claude Code hook, `.claude/hooks/wiki-reminder.cjs`, wired up in `.claude/settings.json`. After a Claude Code session pushes or merges the main repository, the hook reminds it to update this wiki. See [Development](Development#keeping-this-wiki-current).
- Linked this wiki from the README.
- Recorded in `docs/ACCESS.md` and `docs/PLAN.md` that the FamilySearch application was submitted, that the repository is public under the MIT license, and that CI runs on every push to `main`.
- No change to the app itself.

Wiki pages updated with this change: [Development](Development) (how the wiki is kept current) and [Architecture](Architecture) (the `.claude` folder in the repository layout).

### Project foundations (Phase 0)

Commit [`ee72723`](https://github.com/speedyrulz/rulz-ancestry/commit/ee72723). First commit; the first [CI run](https://github.com/speedyrulz/rulz-ancestry/actions/runs/43124323882) passed.

- Set up a pnpm monorepo: the Electron desktop app plus the `core`, `db` and `connectors` packages.
- Added the Electron shell: a sandboxed window with context isolation, a strict content security policy and a typed contract between the window and the main process.
- Added SQLite through `better-sqlite3`, with write-ahead logging, enforced foreign keys and FTS5 full-text search.
- Added UUIDv7 record ids.
- Added validated manifests for eight data sources: WikiTree, Library of Congress, US National Archives Catalog, Open Archives, FamilySearch, the 1950 and 1940 US censuses, and Find a Grave.
- Added 21 unit tests and 7 end-to-end tests. The end-to-end tests run against both the production build and the packaged app.
- Added an NSIS installer build and a CI workflow for Windows.
- Added the project plan and the access checklist under `docs/`.

### Project notes

- The repository was created and made public under the MIT license.
- The FamilySearch developer application was submitted. It is awaiting a response.
- This wiki was created.
