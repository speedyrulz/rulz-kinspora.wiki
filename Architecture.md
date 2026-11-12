# Architecture

RulZ Ancestry is a local-first desktop app. There is no server and no account: the family tree, media and settings live in files on the user's PC, and the app talks directly to public data sources.

## Repository layout

| Path | Contents |
| --- | --- |
| `apps/desktop` | The Electron app: main process, preload script, React user interface, end-to-end tests, installer configuration |
| `packages/core` | Domain logic with no Electron dependency. Today: record ids, date parsing and wording, life-span formatting, the lists of allowed values (sex, name types, event types), and reading and writing GEDCOM text. Later: place parsing, record matching |
| `packages/db` | The tree database: SQLite access through `better-sqlite3`, schema migrations, typed functions for people, names, families and events, undo and redo, search, backup and restore, GEDCOM import and export, and the rule for who may be living. Also the app database that holds settings and the recent-tree list |
| `packages/connectors` | One folder per data source, each with a manifest of its limits and terms |
| `docs` | The project plan and the access checklist |
| `.claude` | Settings for Claude Code sessions in this project, and the hook that prompts for a wiki update after a push or merge. Not part of the app |

The three packages are bundled into the main process at build time. Only `better-sqlite3` stays a separate runtime dependency, because it contains a native binary.

## Processes

An Electron app runs as several processes. This app uses them as follows.

| Process | Runs | May do |
| --- | --- | --- |
| Main | `apps/desktop/src/main` | Everything: files, database, network. Owns the database connections: the app database and the open tree |
| Preload | `apps/desktop/src/preload` | Exposes a fixed list of functions to the page as `window.rulz` |
| Renderer | `apps/desktop/src/renderer` | The React user interface. No access to Node.js, files or the network beyond its own bundled files |

## The contract between the page and the main process

The renderer reaches the main process only through the functions declared in [`apps/desktop/src/shared/ipc.ts`](https://github.com/speedyrulz/rulz-ancestry/blob/main/apps/desktop/src/shared/ipc.ts). There are 36: starting up, creating and opening a tree, listing and reading people, every edit the screens offer, undo and redo, backups, and GEDCOM import and export. Every new feature adds a named function there; the preload script never exposes a general "send anything" call.

- **One file is the contract.** It declares the function list and the shape of every value that crosses. The page does not import the database package, so no Node.js code can end up in the page's bundle.
- **The preload script is built from that list.** A function missing from the list fails the type check, so the page, the preload script and the main process cannot drift apart.
- **Every argument is checked.** [`handlers.ts`](https://github.com/speedyrulz/rulz-ancestry/blob/main/apps/desktop/src/main/handlers.ts) validates each call with a `zod` schema before anything runs. Text has a maximum length, ids must look like ids, and unknown fields are refused.
- **Errors cross as data.** A call returns either `{ ok: true, value }` or `{ ok: false, error }`. The error carries one of five codes: `invalid`, `no-tree`, `not-found`, `rule` or `failed`. An exception thrown across the process boundary would lose its type, so none is thrown.
- **The page cannot name an arbitrary folder.** It can create a tree only in the default folder or in a folder the user picked in the system dialog during this run. It can open only a tree on the recent list or a folder the user picked. A backup is named by a file name that must match the backup pattern, never by a path.
- **The page cannot name a file either.** For a GEDCOM import or export the main process shows the system's open or save dialog and uses the file the user picked there. The page never sends a file path.

[`session.ts`](https://github.com/speedyrulz/rulz-ancestry/blob/main/apps/desktop/src/main/session.ts) holds the open tree, the recent list and the backup rules. It has no Electron dependency, so unit tests run it directly. The few things that need Electron, such as the folder and file dialogs, are passed in.

The start screen still runs the system check from Phase 0. It includes the tree engine: at start-up the main process builds a tree in memory, adds a person, finds them by search, and undoes and redoes the change.

## Security settings

- The renderer runs **sandboxed**, with **context isolation** on and **Node integration** off.
- A **content security policy** allows only the app's own bundled scripts. The production policy is:
  `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'`
- The window **cannot navigate** away from the app page and **cannot open new windows**. An `https` link opens in the user's default browser instead.
- Requests for camera, microphone, location and notifications are **always denied**.
- `<webview>` tags are blocked.
- The main process answers a request only when it comes from the app's own page, and it checks every argument of the request. See the contract above.
- Only **one instance** runs at a time, because two instances writing one database file would conflict.

The end-to-end tests assert the sandbox, the policy and the new-window rule on every run, against both the production build and the packaged app.

## Storage

- **Engine:** SQLite, through `better-sqlite3`. The library ships prebuilt binaries that work in both Node.js and Electron, so nothing is compiled at install time and unit tests run under plain Node.js.
- **Connection settings:** write-ahead logging, `synchronous = NORMAL`, foreign keys enforced, a 5 second busy timeout, and `temp_store = MEMORY`. The last one matters for speed. The undo triggers can abort a write, so SQLite keeps a "statement journal" for every write to a tree, and by default it puts each one in a temporary file. Keeping them in memory made a large import onto disk three times faster.
- **Search:** SQLite FTS5 with the tokenizer `unicode61 remove_diacritics 2`, so a search for "muller" finds "Müller".
- **The app database:** `app.db` in the app's profile folder, `%APPDATA%\RulZ Ancestry`. It holds settings and the list of recent trees, and no family data. If the file is damaged, or was written by a newer version of the app, the app renames it and starts with a new one.
- **Trees:** each tree is its own folder. New trees are made in `Documents\RulZ Ancestry` unless the user picks another folder.
- **Development data stays separate.** A development run (`pnpm dev`) uses `%APPDATA%\RulZ Ancestry (dev)` and `Documents\RulZ Ancestry (dev)`, so it never touches an installed copy's data.
- **Record ids:** UUIDv7, generated by `newId()` in `packages/core`. They sort in the order they were made, including ids made within the same millisecond, and stay unique when two trees are merged. `newId()` takes its random bytes from a pool of 4,096 that it refills from the system, because asking the system on every call took a fifth of the time of a large import.

## The tree database

A family tree is one folder holding a SQLite file, `tree.db`, and a `backups` folder. The file carries its own application id, so the app refuses to open a SQLite file that is not a tree. The code is in `packages/db`. The app creates a tree only in an empty folder, and never creates one as a side effect of opening a folder.

- **Schema version 2** has tables for people, names, families, children and events, plus the change log, the search index and, since version 2, `gedcom_record`, which holds the lines kept from an imported file. Places, sources, citations and media are added by later migrations. A tree at version 1 is upgraded when it is opened. The design is in [section 5 of the plan](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md#5-data-model).
- **Migrations.** Each schema change is a numbered file in `packages/db/src/schema`. The runner applies the missing ones in order, each in one transaction, and records the version in SQLite's `user_version`. It refuses a file made by a newer version of the app.
- **Queries** are hand-written SQL behind typed functions. There is no ORM.
- **Undo and redo.** Code changes a tree only inside `Tree.transact(label, fn)`. Database triggers copy every changed row into a change log as JSON, and the same triggers reject a write made outside `Tree.transact`, so no code path can skip the log. Each `transact` call is one undo step. The history is stored in the tree file and survives closing it.
- **One exception: `Tree.load`.** It fills a tree from a file without recording the rows for undo, and it is refused unless the tree has no people, families, events or kept lines. Recording an import would double its time and the size of the tree file, and undoing an import into an empty tree only gives an empty tree. `Tree.load` clears the undo history and stores the time of the load in the tree.
- **Search.** An FTS5 index over names is kept in step by triggers, including during undo and redo. A query matches partial words, so `joh smi` finds John Smith.
- **Dates** keep the text as typed, plus a day-number range, a qualifier such as "about" or "before", and a calendar. Text that cannot be read is kept as it is.
- **Family rules.** A person cannot be made their own ancestor, so charts can walk a tree without guarding against a loop. A family with nobody in it is removed. A family with one person is removed too, unless it has events of its own.
- **Edits that touch several records are one undo step.** Adding a parent, for example, may create a person, a family and two links. `packages/db/src/actions.ts` wraps these in one `Tree.transact` call.

### Backups

- **When.** A backup is made when a tree is closed and when the app quits, if the tree changed since the newest backup. The user can also ask for one. The app sees a change from the last recorded change and from the time of an import, because an import is not in the change log.
- **How.** SQLite's `VACUUM INTO` writes a compact copy to a temporary file. The app opens the copy, runs SQLite's integrity check, and confirms the application id, the schema version and the last recorded change. Only then is the file renamed into `backups`.
- **How many.** The ten newest are kept, plus the last backup of each month for six months.
- **Restore.** The app first backs up the present state, then replaces `tree.db` with the chosen backup. A restore can therefore be reversed by restoring the backup made just before it.
- **A failed backup never blocks closing.** The app reports the failure and closes the tree anyway.
- **Limits.** Each backup holds the whole undo history, and backups are on the same disk as the tree.

### GEDCOM import and export

GEDCOM is a text format. Each line has a level number, an optional id, a tag such as `NAME` or `BIRT`, and a value. A record is a level-0 line with the lines below it. The app reads versions 5.5.1 and 7.0 and writes both.

The work is split between two packages:

| Where | What it does |
| --- | --- |
| `packages/core/src/gedcom` | Works on bytes and text with no Node.js or database dependency. It decodes the bytes, parses lines into a tree of nodes, writes nodes back to lines, reads and rewrites names, events and the other fields the app has screens for, and rewrites records from one version to the other |
| `packages/db/src/gedcom` | Puts a parsed file into a tree (`import.ts`), builds a file from a tree (`export.ts`), and reads the kept lines (`store.ts`) |

**The design goal is that an import followed by an export gives the same file.** Three choices make that work:

- **Every node keeps the lines it was read from.** The writer uses those lines for a node nobody changed and writes a changed node afresh. Code that changes a node calls `touch()` on it, which drops its original lines.
- **Every line of the file is stored.** People, names, events, families and child links go into the ordinary tables. All lines also go into `gedcom_record`, one row per record, with the record split into parts. Each part is either a line the app has no screen for, or a name, event or link together with the id of the row it became. These rows are written once by the import and never changed.
- **The export patches; it does not regenerate.** For each part that became a row, the export reads the original lines again and compares the result with the tree. If they agree, the original lines are written. If a field differs, only that field's line is rewritten. This is why reading and writing a field are one pair of functions, such as `readName` and `patchName`. A change to how a line is read would change what the export thinks was edited in trees imported earlier.

Other points:

- **An import always makes a new tree.** It runs through `Tree.load`, described above.
- **The reader does not stop at a bad line.** It accepts indentation, any line ending, a byte-order mark, lines without a level number and jumps in level. Each is read as well as possible and reported with its line number. The first 200 reports of a file are listed and the rest are counted.
- **Character sets.** The reader handles UTF-8, UTF-16, ANSEL, Windows-1252 and the old IBM PC set (code page 437). It checks the bytes and does not only trust the header. The export always writes UTF-8.
- **Repairs are reported, not hidden.** A link that only one side of the file states is made. A link that would make a person their own ancestor is not made. A line that points at a record missing from the file is kept as written.
- **Where new items go in an export.** Original lines keep their places. An item added in the app goes after the last original line of its kind. New people and families get the first free ids of the forms `I1` and `F1`.
- **Exporting in the other version** applies a fixed set of rewrites: note records, dates, values that changed case, tags only one version has, media types and language names. An item with no rule is written as it is and counted, and the export dialog shows the count.
- **Who may be living.** `packages/db/src/living.ts` treats a person as possibly living unless they are marked deceased, have a death, burial, cremation or probate recorded, or took part in an event more than 110 years ago. An export leaves these people out unless the user chooses otherwise. A family with a left-out partner is written without its events and kept lines, and lines that point at a left-out record are removed.
- **Limits.** The import runs in one blocking step in the main process, so the window does not respond while it runs. Files over 256 MB and GEDZip files (`.gdz`) are refused. The kept lines of a deleted person stay in the tree file, so that undo can bring the person back complete.

## Planned: the optional AI assistant

Phase 4b adds an optional mode in which Claude proposes record matches. A planned package, `packages/ai`, will hold one set of tools that run in the main process. The tools can read the tree, search through the connectors and file a proposal for the user. None of them can edit the tree, read a file or fetch a URL. The user's own Claude app will reach these tools through a small local tool server (MCP) that forwards each call to the running app. See the [Roadmap](Roadmap#the-optional-ai-assistant-phase-4b) and [section 7 of the plan](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md#7-ai-assistant-optional).

## Data-source connectors

Every source has a **manifest**, validated when the app starts. It records:

- the access tier: live API, downloadable dataset, or link-only;
- how to authenticate: nothing, an API key, or OAuth 2 with PKCE;
- the rate limit, and whether the source published it or the project chose it;
- any monthly or daily quota;
- how long results may be cached, and whether images may be stored;
- the credit line to show beside results, and the terms URL;
- the date the terms were last checked.

From Phase 3, one shared HTTP client will read these values and enforce them, so a connector cannot exceed what its source permits. See [Data Sources](Data-Sources) for the sources defined so far.

## Build and packaging

- **Build:** `electron-vite` produces three bundles in `apps/desktop/out`: main (ES module), preload (one CommonJS file, as the sandbox requires) and renderer.
- **Installer:** `electron-builder` produces an NSIS installer for 64-bit Windows. The app code is packed into an `asar` archive; the SQLite binary is kept outside it, because native binaries cannot load from inside the archive.
- **Signing:** none yet. The planned Microsoft Store package (MSIX) is signed by the Store.

## Decisions worth knowing

| Decision | Reason |
| --- | --- |
| TypeScript 6.0, not 7 | `typescript-eslint` does not support TypeScript 7 yet |
| Electron version pinned exactly | `electron-builder` requires an exact version, and the runtime should change only on purpose |
| pnpm hoisted `node_modules` | `electron-builder` finds production dependencies reliably in a flat layout |
| No native rebuild step | `better-sqlite3` 13 uses N-API binaries that run unchanged in Electron |
| Prefer a slightly older dependency over a release published in the last few days | pnpm holds back very new releases as a supply-chain precaution; the project keeps that check on |
