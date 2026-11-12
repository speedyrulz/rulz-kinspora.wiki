# Roadmap

The work is split into phases. Each phase has a test that decides when it is done. The full plan, with the reasoning behind each choice, is in [docs/PLAN.md](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md).

| Phase | Scope | Done when | Status |
| --- | --- | --- | --- |
| 0. Foundations | Repository, monorepo, CI, packaging, data-source manifests, access checklist | An installer builds and the packaged app opens a window | **Done** 2026-11-11 |
| 1. Core tree | Database schema, person and family editing, charts, own-tree search, GEDCOM 5.5.1 and 7.0 import and export, undo, backups | A 10,000-person GEDCOM exported from Ancestry imports in under 10 seconds and round-trips with no differences | **In progress.** Part 1a done 2026-11-11 |
| 2. Sources, media, places | Citations, media store and deep-zoom viewer, place gazetteer, map, timeline | A scanned record can be attached, cited and viewed at full zoom | Planned |
| 3. Federated search | Shared HTTP client with rate limiting and caching; WikiTree, Wikidata, Library of Congress, Open Archives, US National Archives, Internet Archive; link-only sources and the clip form | A search returns results grouped by source, and one click attaches a record as a citation | Planned |
| 4. Hints | Matching engine, background job scheduler, hints inbox, side-by-side compare | Hints appear for an imported tree, and precision is measured on a labelled test set | Planned |
| 4b. AI assistant (optional) | Tools that let Claude read the tree, search the sources and propose matches; a connector for the user's own Claude app; AI hints with reasons quoted from the record; consent, masking of living people and an activity log; then support for the user's own API key | From Claude Desktop, asking for records for one person puts proposals in the hints inbox, each with reasons quoted from the record, and precision is measured on the Phase 4 test set | Planned |
| 5. Data packs and more sources | Pack manager, 1950 US census name index, Open Archives dumps; Geni, regional newspapers, FamilySearch if approved | Packs install, search offline and uninstall cleanly | Planned |
| 6. Release | Reports, accessibility, app icon, auto-update, MSIX package, Microsoft Store submission, user documentation | Installable from the Microsoft Store and GitHub Releases | Planned |
| 7. DNA and extras | Local analysis of raw DNA files; transcription of record images, locally or through the AI assistant | Open-ended | Later |

## Phase 1 in parts

| Part | Scope | Status |
| --- | --- | --- |
| 1a | Tree database layer: migrations, schema, people, names, families, events, dates, undo and redo, own-tree search | **Done** 2026-11-11 |
| 1b | Tree screens: create and open a tree folder, person list and page, editing, undo and redo, search box, backups | **Next** |
| 1c | GEDCOM 5.5.1 and 7.0 import and export | Not started |
| 1d | Charts, relationship calculator, duplicate detection and merge | Not started |

### What part 1a delivered

- A migration runner and schema version 1 for the tree database.
- Typed functions for people, names, families, children and events.
- Undo and redo for every change, kept in the tree file so the history survives closing the tree.
- Search of your own tree by name, ignoring case and accents.
- Date parsing for GEDCOM 5.5.1 and 7.0 dates and common English forms.
- A tree folder format: one folder holding `tree.db`.
- 103 unit tests and 8 end-to-end tests.

Not done in part 1a:

- No screens. The window cannot create or edit a tree yet.
- Places are kept as typed text. A place table arrives with the gazetteer in Phase 2.
- Hebrew and French Republican dates are stored but not converted, so they do not sort.
- Numeric dates such as 12/03/1881 are kept as text, because the day and month order is ambiguous. Month names are read in English only.
- The change log grows without limit. It needs a pruning rule before a release.

## The optional AI assistant (Phase 4b)

Claude plans searches, reads the results and proposes matches. The user confirms or rejects each one. The feature is off by default, and the app works fully without it.

Anthropic does not allow an app to offer its own Claude sign-in or to use a person's Claude plan credentials. The plan therefore has three ways to connect:

| Route | How the user connects | What pays for it | Status |
| --- | --- | --- | --- |
| A. Connector for the user's Claude app | Installs this app's connector in Claude Desktop or Claude Code | The user's Claude plan, as ordinary use of Anthropic's own app | Built first |
| B. The user's own Claude Code, started by this app | Installs Claude Code and signs in to it themselves | The user's plan today; Anthropic may change this | Built only if Anthropic confirms it is permitted |
| C. The user's own API key | Enters a key from Claude Console | Pay-per-use API billing | Built second |

Limits on the AI: its tools can read and propose but cannot edit the tree; every reason it gives must quote the record, and the app checks the quote; searches go through the same connectors and rate limits as everything else; living people are masked unless the user opts in; DNA data is never sent. Details are in [section 7 of the plan](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md#7-ai-assistant-optional).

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
| Anthropic's confirmation that this app may start the user's own Claude Code | Not yet asked | Route B of the AI assistant only (Phase 4b) |
| Each source's terms on sending its record text to an AI service | Not yet checked | Phase 4b |
| Keys for Geni, DPLA, Europeana, Trove, DigitalNZ | Not yet requested; terms still to confirm | Phase 5 |
| Microsoft Store developer account | Not yet registered | Phase 6 |

Nothing in Phases 1 and 2 depends on any of these.

## Decisions

| Decision | Outcome |
| --- | --- |
| Stack | Electron, TypeScript, React, SQLite |
| Open source or private | Public on GitHub under the MIT license (2026-11-11) |
| Apply to FamilySearch | Applied (2026-11-11) |
| AI assistant routes | Route A first, then C; B only if Anthropic confirms it (2026-11-11) |
| Region priority, which sets the order connectors are built | Open. Default: United States, then Netherlands, United Kingdom and Ireland, Australia and New Zealand |
