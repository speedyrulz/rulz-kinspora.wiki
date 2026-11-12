# Changelog

Newest first. An entry is added after every push or merge to `main`.

## 2026-11-11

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
