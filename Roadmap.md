# Roadmap

The work is split into phases. Each phase has a test that decides when it is done. The full plan, with the reasoning behind each choice, is in [docs/PLAN.md](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md).

| Phase | Scope | Done when | Status |
| --- | --- | --- | --- |
| 0. Foundations | Repository, monorepo, CI, packaging, data-source manifests, access checklist | An installer builds and the packaged app opens a window | **Done** 2026-11-11 |
| 1. Core tree | Database schema, person and family editing, charts, own-tree search, GEDCOM 5.5.1 and 7.0 import and export, undo, backups | A 10,000-person GEDCOM exported from Ancestry imports in under 10 seconds and round-trips with no differences | **Next** |
| 2. Sources, media, places | Citations, media store and deep-zoom viewer, place gazetteer, map, timeline | A scanned record can be attached, cited and viewed at full zoom | Planned |
| 3. Federated search | Shared HTTP client with rate limiting and caching; WikiTree, Wikidata, Library of Congress, Open Archives, US National Archives, Internet Archive; link-only sources and the clip form | A search returns results grouped by source, and one click attaches a record as a citation | Planned |
| 4. Hints | Matching engine, background job scheduler, hints inbox, side-by-side compare | Hints appear for an imported tree, and precision is measured on a labelled test set | Planned |
| 5. Data packs and more sources | Pack manager, 1950 US census name index, Open Archives dumps; Geni, regional newspapers, FamilySearch if approved | Packs install, search offline and uninstall cleanly | Planned |
| 6. Release | Reports, accessibility, app icon, auto-update, MSIX package, Microsoft Store submission, user documentation | Installable from the Microsoft Store and GitHub Releases | Planned |
| 7. DNA and extras | Local analysis of raw DNA files, optional local AI transcription | Open-ended | Later |

## What Phase 0 delivered

- A pnpm monorepo with four packages: the desktop app, `core`, `db` and `connectors`.
- An Electron window that runs sandboxed and shows a system check.
- SQLite with full-text search working inside the packaged app.
- Manifests for eight data sources, each recording its rate limit and terms.
- 21 unit tests and 7 end-to-end tests. The end-to-end tests run against both the production build and the packaged app.
- A Windows installer (NSIS, 64-bit, unsigned) built by `pnpm package` and by CI.

Not done in Phase 0:

- The installer has no app icon and is unsigned, so Windows SmartScreen warns when it is run. Signing comes with the Microsoft Store package in Phase 6.
- There is no published release yet. To try the app, build it from source (see [Development](Development)).

## Waiting on outside parties

| Item | State | Needed for |
| --- | --- | --- |
| FamilySearch developer application | Submitted 2026-11-11, awaiting a response | The optional FamilySearch connector in Phase 5 |
| US National Archives Catalog API key | Not yet requested | Phase 3 |
| Keys for Geni, DPLA, Europeana, Trove, DigitalNZ | Not yet requested; terms still to confirm | Phase 5 |
| Microsoft Store developer account | Not yet registered | Phase 6 |

Nothing in Phases 1 and 2 depends on any of these.

## Decisions

| Decision | Outcome |
| --- | --- |
| Stack | Electron, TypeScript, React, SQLite |
| Open source or private | Public on GitHub under the MIT license (2026-11-11) |
| Apply to FamilySearch | Applied (2026-11-11) |
| Region priority, which sets the order connectors are built | Open. Default: United States, then Netherlands, United Kingdom and Ireland, Australia and New Zealand |
