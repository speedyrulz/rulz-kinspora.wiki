# Changelog

Newest first. An entry is added after every push or merge to `main`.

## 2026-11-11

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
