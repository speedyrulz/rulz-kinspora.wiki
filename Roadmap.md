# Roadmap

The work is split into phases. Each phase has a test that decides when it is done. The full plan, with the reasoning behind each choice, is in [docs/PLAN.md](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md).

| Phase | Scope | Done when | Status |
| --- | --- | --- | --- |
| 0. Foundations | Repository, monorepo, CI, packaging, data-source manifests, access checklist | An installer builds and the packaged app opens a window | **Done** 2026-11-11 |
| 1. Core tree | Database schema, person and family editing, charts, own-tree search, GEDCOM 5.5.1 and 7.0 import and export, undo, backups | A 10,000-person GEDCOM exported from Ancestry imports in under 10 seconds and round-trips with no differences | **In progress.** Parts 1a and 1b done 2026-11-11 |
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
| 1b | Tree screens: create and open a tree folder, person list and page, editing, undo and redo, search box, backups | **Done** 2026-11-11 |
| 1c | GEDCOM 5.5.1 and 7.0 import and export | **Next** |
| 1d | Charts, relationship calculator, duplicate detection and merge | Not started |

### What part 1b delivered

- A start screen: create a tree by name, open a tree folder, or reopen a recent tree. The tree that was open at quit reopens at the next start.
- A tree screen: everyone by surname, a name search, and a page for one person with their names, events, parents, brothers and sisters, partners and children. All of it can be edited there.
- A form for adding a person or a relative, which shows how each date was read before it is saved.
- Undo and redo for every edit the screens offer, with named steps, on buttons and on Ctrl+Z and Ctrl+Y.
- Backups when a tree is closed or the app quits, and on request, with a dialog to list and restore them. The ten newest are kept, plus the last of each month for six months.
- A checked contract of 33 functions between the page and the main process.
- 206 unit tests and 17 end-to-end tests.

Measured on a 10,000-person tree: the first 100 rows of the list load in 33 ms, a search takes under 35 ms, and a backup takes 0.2 seconds.

Changed from part 1a: deleting or unlinking a person now also removes a family left with one person and no events of its own.

Not done in part 1b:

- A tree cannot be renamed, moved or deleted inside the app. Moving the folder in File Explorer and opening it again works.
- The tree is not drawn. Charts are part 1d; until then relatives are reached through the list and the links on a person's page.
- One parent cannot be removed for one child only. "Remove from this family" takes the person away from both parents.
- A second set of parents can be added only once the first set has two parents.
- Witnesses and events shared by several people have no screen yet.
- Living or deceased is not worked out from events. A person with a death date shows "Not stated" until it is set by hand.
- Each backup holds the whole undo history, so a backup of the 10,000-person test tree is 26 MB and up to 16 are kept.
- Backups are kept on the same disk as the tree.
- The backup on quitting runs in one blocking step. A very large tree would delay the exit.
- The Windows folder picker is replaced by a stand-in in the automated tests, so the real one is not covered by a test.
- Dark colours follow the Windows setting, but only the light colours were checked by eye.

### What part 1a delivered

- A migration runner and schema version 1 for the tree database.
- Typed functions for people, names, families, children and events.
- Undo and redo for every change, kept in the tree file so the history survives closing the tree.
- Search of your own tree by name, ignoring case and accents.
- Date parsing for GEDCOM 5.5.1 and 7.0 dates and common English forms.
- A tree folder format: one folder holding `tree.db`.
- 103 unit tests and 8 end-to-end tests.

Not done in part 1a:

- No screens. They arrived with part 1b.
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
