# Changelog

Newest first. An entry is added after every push or merge to `main`.

## 2026-11-11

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
