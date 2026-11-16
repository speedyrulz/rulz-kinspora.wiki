# Architecture

RulZ Kinspora (called RulZ Ancestry until 2026-11-15) is a local-first desktop app. There is no server and no account: the family tree, media and settings live in files on the user's PC, and the app talks directly to public data sources.

## Repository layout

| Path | Contents |
| --- | --- |
| `apps/desktop` | The Electron app: main process, preload script, React user interface, end-to-end tests, installer configuration |
| `packages/core` | Domain logic with no Electron dependency. Today: record ids, date parsing and wording, life-span formatting, the lists of allowed values (sex, name types, event types), reading and writing GEDCOM text, including source records, citation lines, media records and the lines that name a file, chart layout, relationship names, the scoring of possible duplicates, telling the kind of a file from its first bytes, and the folding, wording and ranking of place names. Later: matching against records from outside sources |
| `packages/db` | The tree database: SQLite access through `better-sqlite3`, schema migrations, typed functions for people, names, families and events, undo and redo, search, backup and restore, GEDCOM and GEDZip import and export, the rule for who may be living, the people a chart needs, the relationship search, the duplicate scan and merging, sources and citations, the media folder with the files attached to records, a reader and writer for zip archives, the places of a tree with their links, and the gazetteer file, which it builds from GeoNames' lists and searches, and the data pack file (`pack.ts`). Also the app database that holds settings and the recent-tree list |
| `packages/connectors` | One folder per data source, each with a manifest of its limits and terms; the shared HTTP client; the WikiTree search; and the builder of search links for sites the app never fetches |
| `packages/ai` | The rules of the optional AI assistant: what its tools may read of a tree and of a record, the tools and what each takes, the limits on what may be asked of a source, and the checks of a quote and of a proposal. Also a tool that measures an AI's proposals on made-up cases (`scripts/measure.mjs`), which the app does not use |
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

The renderer reaches the main process only through the functions declared in [`apps/desktop/src/shared/ipc.ts`](https://github.com/speedyrulz/rulz-kinspora/blob/main/apps/desktop/src/shared/ipc.ts). There are 62: starting up, creating and opening a tree, listing and reading people, every edit the screens offer, undo and redo, backups, GEDCOM import and export, charts, relationships, the duplicate list and merging, sources and citations, and pictures and documents. Every new feature adds a named function there; the preload script never exposes a general "send anything" call.

- **One file is the contract.** It declares the function list and the shape of every value that crosses. The page does not import the database package, so no Node.js code can end up in the page's bundle.
- **The preload script is built from that list.** A function missing from the list fails the type check, so the page, the preload script and the main process cannot drift apart.
- **Every argument is checked.** [`handlers.ts`](https://github.com/speedyrulz/rulz-kinspora/blob/main/apps/desktop/src/main/handlers.ts) validates each call with a `zod` schema before anything runs. Text has a maximum length, ids must look like ids, and unknown fields are refused.
- **Errors cross as data.** A call returns either `{ ok: true, value }` or `{ ok: false, error }`. The error carries one of five codes: `invalid`, `no-tree`, `not-found`, `rule` or `failed`. An exception thrown across the process boundary would lose its type, so none is thrown.
- **The page cannot name an arbitrary folder.** It can create a tree only in the default folder or in a folder the user picked in the system dialog during this run. It can open only a tree on the recent list or a folder the user picked. A backup is named by a file name that must match the backup pattern, never by a path.
- **The page cannot name a file either.** For a GEDCOM import or export, for adding pictures and documents, and for giving the tree a file that an imported GEDCOM file only names, the main process shows the system's open or save dialog and uses the file or folder the user picked there. The page never sends a file path. A file that is in a tree is named by the id of its row.

[`session.ts`](https://github.com/speedyrulz/rulz-kinspora/blob/main/apps/desktop/src/main/session.ts) holds the open tree, the recent list and the backup rules. It has no Electron dependency, so unit tests run it directly. The few things that need Electron, such as the folder and file dialogs, are passed in.

The start screen still runs the system check from Phase 0. It includes the tree engine: at start-up the main process builds a tree in memory, adds a person, finds them by search, and undoes and redoes the change.

## Security settings

- The renderer runs **sandboxed**, with **context isolation** on and **Node integration** off.
- A **content security policy** allows only the app's own bundled scripts. The production policy is:
  `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob: rulz-media:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'`
- **Pictures reach the page through the app's own `rulz-media:` scheme.** The main process answers it only from the media folder of the open tree, and only for an address that names a file by the id of its row. See [Pictures and documents](#pictures-and-documents).
- **A file is never run.** The app hands a file to another program only when its kind is on a fixed list of pictures, documents, sound and film. Any other file is only shown in its folder.
- **The app opens no path a GEDCOM file names.** A GEDCOM file from someone else can name any path on the computer. A file comes into a tree only from the zip archive the GEDCOM file came in, by a path that stays inside the archive, or from a file or folder the user picked in the system dialog. The page is served nothing for a file the tree does not hold.
- **Nothing is written under a name from an archive.** The zip reader hands out bytes, and the media folder files them under the hash of their contents. An entry larger than the limit is not unpacked, whatever size the archive states. See [Pictures and documents in GEDCOM files](#pictures-and-documents-in-gedcom-files).
- **The app makes one kind of request to the internet:** the download of the place list, when the user presses its button. The main process asks one host for ten files whose addresses are fixed in the code, follows no redirect, and sends nothing about the user or the tree. See [Places and the gazetteer](#places-and-the-gazetteer). The page itself can reach nothing outside the app.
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
- **The app database:** `app.db` in the app's profile folder, `%APPDATA%\RulZ Kinspora`. A profile from before the new name is renamed into place at the first start; if the old folder is in use, it is used as it is and the rename is tried again at the next start. Nothing is copied, merged or deleted. It holds settings, the list of recent trees and the activity log of the optional AI assistant, and no family data. If the file is damaged, or was written by a newer version of the app, the app renames it and starts with a new one.
- **Trees:** each tree is its own folder. New trees are made in `Documents\RulZ Kinspora` unless the user picks another folder; trees are never moved, so where `Documents\RulZ Ancestry` exists from before the new name it stays the default.
- **Development data stays separate.** A development run (`pnpm dev`) uses `%APPDATA%\RulZ Kinspora (dev)` and `Documents\RulZ Kinspora (dev)`, so it never touches an installed copy's data.
- **Record ids:** UUIDv7, generated by `newId()` in `packages/core`. They sort in the order they were made, including ids made within the same millisecond, and stay unique when two trees are merged. `newId()` takes its random bytes from a pool of 4,096 that it refills from the system, because asking the system on every call took a fifth of the time of a large import.

## The tree database

A family tree is one folder holding a SQLite file, `tree.db`, a `backups` folder and, once a file has been added, a `media` folder. The tree file carries its own application id, so the app refuses to open a SQLite file that is not a tree. The code is in `packages/db`. The app creates a tree only in an empty folder, and never creates one as a side effect of opening a folder.

- **Schema version 9** has tables for people, names, families, children, events, sources, citations and media, plus the change log and the search index. Version 2 added `gedcom_record`, which holds the lines kept from an imported file. Version 3 added `not_duplicate`, the pairs the user has marked as different people, and `merged_record`, which says which record each merged record went into. Version 4 added `source`, `citation` and `citation_link`, described under [Sources and citations](#sources-and-citations). Version 5 added `media` and `media_link`, described under [Pictures and documents](#pictures-and-documents). Version 6 added the column `media.origin` and the table `gedcom_media`, and made rows of the media lines of trees imported earlier, described under [Pictures and documents in GEDCOM files](#pictures-and-documents-in-gedcom-files). Version 7 added a `note` column to `person`, `event` and `source`, and filled it in from the kept lines of trees imported earlier (`packages/db/src/gedcom/notes.ts`); the `NOTE` line of a person carries the mark `note` in `gedcom_record`, and the note of an event or a source is read from its own lines on export. Version 8 added `place`, described under [Places and the gazetteer](#places-and-the-gazetteer). Version 9 added the web address and the day consulted to `citation` (`url`, `accessed_at`) and the column `source.connector_id`, which marks the one source a tree keeps for a site; it filled the addresses in from the kept lines of trees imported earlier. The design is in [section 5 of the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#5-data-model).
- **Migrations.** Each schema change is a numbered file in `packages/db/src/schema`. The runner applies the missing ones in order, each in one transaction, and records the version in SQLite's `user_version`. It refuses a file made by a newer version of the app.
- **Upgrades.** A tree at an earlier version is upgraded when it is opened, and an earlier build can then no longer open it. The app first copies the tree to its backups folder, and does not upgrade it if that copy fails. Nothing is written when the newest backup already holds the same data, which is the usual case, because a tree is backed up when it is closed.
- **Queries** are hand-written SQL behind typed functions. There is no ORM.
- **Undo and redo.** Code changes a tree only inside `Tree.transact(label, fn)`. Database triggers copy every changed row into a change log as JSON, and the same triggers reject a write made outside `Tree.transact`, so no code path can skip the log. Each `transact` call is one undo step. The history is stored in the tree file and survives closing it.
- **One exception: `Tree.load`.** It fills a tree from a file without recording the rows for undo, and it is refused unless the tree has no people, families, events or kept lines. Recording an import would double its time and the size of the tree file, and undoing an import into an empty tree only gives an empty tree. `Tree.load` clears the undo history and stores the time of the load in the tree.
- **Search.** An FTS5 index over names is kept in step by triggers, including during undo and redo. A query matches partial words, so `joh smi` finds John Smith.
- **Dates** keep the text as typed, plus a day-number range, a qualifier such as "about" or "before", and a calendar. Text that cannot be read is kept as it is.
- **Family rules.** A person cannot be made their own ancestor, so charts can walk a tree without guarding against a loop. A family with nobody in it is removed. A family with one person is removed too, unless it has events of its own.
- **Edits that touch several records are one undo step.** Adding a parent, for example, may create a person, a family and two links. `packages/db/src/actions.ts` wraps these in one `Tree.transact` call.

### Backups

- **When.** A backup is made when a tree is closed and when the app quits, if the tree changed since the newest backup. One is also made before a tree is upgraded to a newer schema version. The user can also ask for one. The app sees a change from the last recorded change and from the time of an import, because an import is not in the change log.
- **How.** SQLite's `VACUUM INTO` writes a compact copy to a temporary file. The app opens the copy, runs SQLite's integrity check, and confirms the application id, the schema version and the last recorded change. Only then is the file renamed into `backups`.
- **How many.** The ten newest are kept, plus the last backup of each month for six months.
- **Restore.** The app first backs up the present state, then replaces `tree.db` with the chosen backup. A restore can therefore be reversed by restoring the backup made just before it.
- **A failed backup never blocks closing.** The app reports the failure and closes the tree anyway.
- **Limits.** Each backup holds the whole undo history, and backups are on the same disk as the tree. A backup is a copy of `tree.db` only. It does not hold the media folder, and the Backups dialog says so once a tree has files. Because a file in the media folder is never removed, a restored backup still finds every file its rows name.

### GEDCOM import and export

GEDCOM is a text format. Each line has a level number, an optional id, a tag such as `NAME` or `BIRT`, and a value. A record is a level-0 line with the lines below it. The app reads versions 5.5.1 and 7.0 and writes both.

The work is split between two packages:

| Where | What it does |
| --- | --- |
| `packages/core/src/gedcom` | Works on bytes and text with no Node.js or database dependency. It decodes the bytes, parses lines into a tree of nodes, writes nodes back to lines, reads and rewrites names, events and the other fields the app has screens for, and rewrites records from one version to the other |
| `packages/db/src/gedcom` | Puts a parsed file into a tree (`import.ts`), builds a file from a tree (`export.ts`), and reads the kept lines (`store.ts`) |

**The design goal is that an import followed by an export gives the same file.** Three choices make that work:

- **Every node keeps the lines it was read from.** The writer uses those lines for a node nobody changed and writes a changed node afresh. Code that changes a node calls `touch()` on it, which drops its original lines.
- **Every line of the file is stored.** People, names, events, families, child links, sources, citations, and pictures and documents go into the ordinary tables. All lines also go into `gedcom_record`, one row per record, with the record split into parts. Each part is either a line the app has no screen for, or a name, event, link or citation together with the id of the row it became. These rows are written once by the import. A migration may add such ids to them when a later version gives a table to something that was kept as written; the lines themselves are never changed.
- **The export patches; it does not regenerate.** For each part that became a row, the export reads the original lines again and compares the result with the tree. If they agree, the original lines are written. If a field differs, only that field's line is rewritten. This is why reading and writing a field are one pair of functions, such as `readName` and `patchName`. A change to how a line is read would change what the export thinks was edited in trees imported earlier.

Other points:

- **An import always makes a new tree.** It runs through `Tree.load`, described above.
- **The reader does not stop at a bad line.** It accepts indentation, any line ending, a byte-order mark, lines without a level number and jumps in level. Each is read as well as possible and reported with its line number. The first 200 reports of a file are listed and the rest are counted.
- **Character sets.** The reader handles UTF-8, UTF-16, ANSEL, Windows-1252 and the old IBM PC set (code page 437). It checks the bytes and does not only trust the header. The export always writes UTF-8.
- **Repairs are reported, not hidden.** A link that only one side of the file states is made. A link that would make a person their own ancestor is not made. A line that points at a record missing from the file is kept as written.
- **Where new items go in an export.** Original lines keep their places. An item added in the app goes after the last original line of its kind. New people, families and sources get the first free ids of the forms `I1`, `F1` and `S1`.
- **Exporting in the other version** applies a fixed set of rewrites: note records, dates, values that changed case, tags only one version has, media types and language names. An item with no rule is written as it is and counted, and the export dialog shows the count.
- **Who may be living.** `packages/db/src/living.ts` treats a person as possibly living unless they are marked deceased, have a death, burial, cremation or probate recorded, or took part in an event more than 110 years ago. An export leaves these people out unless the user chooses otherwise. A family with a left-out partner is written without its events and kept lines, and lines that point at a left-out record are removed.
- **Deleted and merged records.** A line that points at a person or family deleted since the import is not written. After a merge, the record kept is written with the kept lines of the record merged into it, a name or event that moved keeps the lines that were under it, and a line that pointed at the merged record points at the record kept.
- **Pictures and documents** are read into the media tables and written back, and a GEDZip file carries the files themselves. See [Pictures and documents in GEDCOM files](#pictures-and-documents-in-gedcom-files).
- **Limits.** The import runs in one blocking step in the main process, so the window does not respond while it runs. A GEDCOM file over 256 MB is refused, also when it is inside a GEDZip file. The kept lines of a deleted or merged person stay in the tree file, so that undo can bring the person back complete.

### Charts

A chart is made in three steps, each in its own place:

| Where | What it does |
| --- | --- |
| `packages/db/src/charts.ts` | Reads the people a chart needs. Ancestors come back numbered as in an Ahnentafel: the person is 1, and the parents of number n are 2n and 2n+1. Descendants come back as a tree of partnerships, each with its children |
| `packages/core/src/chart.ts` | Turns those into positions: where each box goes and the path of each line. It knows nothing of names, colours or the screen |
| `apps/desktop/src/renderer/src/components/ChartView.tsx` | Draws the result and handles zoom, dragging and clicks |

- **No chart library.** The layout is plain arithmetic, so it is tested without a database or a screen, and no dependency was added for it.
- **Box charts read left to right.** A pedigree has the person on the left and each older generation one column to the right. A descendant chart has each younger generation one column to the right. An hourglass puts the ancestors to the right of the person and the descendants to the left.
- **Ancestors.** A person without recorded parents takes one row. A person with parents sits midway between them. An unknown parent still gets a row, so the father's side is always above and the mother's below. A person with two sets of parents is drawn with their birth parents.
- **Descendants.** Each partner is stacked under the person. The children of a partnership hang from that partner's box, and each partnership's line has its own bend, so the lines of two partnerships do not run together.
- **The fan** is a half circle above the person with one ring per generation and the father's side on the left. It shows at most six generations of ancestors. Text runs along the ring in the inner three rings and outward in the outer three.
- **Drawing.** In the box charts each person is an HTML button placed over one SVG that holds the lines. The fan is drawn in SVG. Zoom is a CSS scale.
- **Limits.** The database returns at most 10 generations and 1,000 descendants, and says when it stopped short. The screen offers up to 8 generations including the person (7 for the fan).

### Relationships

- **The search** is `findRelationship` in `packages/db/src/relationship.ts`. It walks up from each of the two people, noting every ancestor with the shortest distance to them, and takes the ancestors both have.
- **Only the nearest shared ancestors count.** A shared ancestor one of whose children is also shared adds nothing, because the two people are already related through that child.
- **Each nearest shared ancestor, or couple, is one relationship.** Two shared ancestors reached through the same child on both sides are a couple. One shared ancestor alone gives a "half" relationship. Two people can have several relationships; the closest is the answer and the others are listed after it.
- **Without a shared ancestor** the search looks for a partnership: the two are partners, or one is the partner of a blood relative of the other. Anything further is reported as no relationship.
- **The name** comes from `packages/core/src/kinship.ts`. It needs only two counts, the generations up to the shared ancestor and down to the other person, plus whether the relationship is "half" and the sex of the person named. "Husband" and "wife" are used only when a marriage event is recorded; otherwise the word is "partner".
- **The main process sends the finished wording,** so the page holds no naming rules.

### Duplicates and merging

- **Scoring** is `scoreDuplicate` in `packages/core/src/match.ts`. It compares two people and gives a score from 0 to 100 with the reasons in words. Names count for up to 50 points and are compared after removing case and accents, by sound (Soundex) and by spelling (Jaro-Winkler). Years of birth and death, places, parents and partners add points, and years far apart take points away. A pair is listed from 50 points.
- **The scan** is `findDuplicates` in `packages/db/src/duplicates.ts`. It reads everyone into memory and does not compare every pair, which would be 50 million comparisons for 10,000 people. Two people are compared only when they share a group. The groups come from the surname in three ways: by sound, by its first four letters, and without its first letter.
- **Limits of the scan.** A group of more than 300 people is split by the first letter of the given name. The scan takes the smallest groups first and stops after four million comparisons. It returns the 200 best pairs and the total found, and says when it stopped early. It runs in one blocking step in the main process.
- **The sound codes are not stored.** They are worked out in memory during a scan.
- **A merge** is `mergePersons` in `packages/db/src/merge.ts`, in one `Tree.transact` call, so it is one undo step. It moves the names, events and family links of one record to the other, keeping the id of every row. It drops a name or event only when it repeats one exactly, and not even then when it has a citation, has a file attached, or the imported file has lines of its own under it, such as a note. Citations and files of the person and of a joined family move to the record kept. Two families with the same two partners become one.
- **Refused merges.** A person cannot be merged with themself, with their own ancestor or descendant, or with their partner.
- **`merged_record` is what lets an export follow a merge.** It maps the id of the record that went away to the record kept, and it is recorded for undo like every other table.
- **Nothing is merged automatically.** The scan only lists pairs. `markNotDuplicate` stores a pair the user rejected, and the scan leaves it out from then on.

### Sources and citations

A source is where information comes from, such as a census or a register. A citation is one place in a source and what it says there. A citation supports one or more facts: a name, an event, a family, or a person as a whole.

| Where | What it does |
| --- | --- |
| `packages/core/src/gedcom/sources.ts` | Reads a source record and a citation line into fields, and rewrites only the lines of the fields that changed (`readSource` and `patchSource`, `readCitation` and `patchCitation`) |
| `packages/db/src/sources.ts` | The functions the screens use: add, edit, delete and list sources; add, edit, link, unlink and delete citations; the citations of a fact, of a person and of a source |
| `packages/db/src/gedcom/citations.ts` | `CitationLoader`, which turns the citation lines of a file into rows. The import and the version 4 migration both use it |

- **Three tables.** `source` holds a source. `citation` holds one place in a source. `citation_link` says which fact a citation supports, so one citation can support several facts and is edited once for all of them.
- **A link has one column per kind of fact:** person, family, event and name. Exactly one is filled. Each is a real foreign key, so deleting the fact removes the link, and the database refuses a link to something that does not exist. One column holding "kind and id" would have neither.
- **A citation exists only while it supports something.** A database trigger deletes a citation when its last link goes. The trigger acts only while a change is being recorded, so the change log holds both deletions and one Undo writes both rows back. A trigger that also acted during undo and redo would work against the replay.
- **Lines that say the same are one citation.** Ancestry writes a citation out again under every fact it supports. The import makes one citation of the lines that cite the same source in exactly the same words, with one link per fact.
- **The kept lines are marked, not rewritten.** In `gedcom_record`, a citation line under a person or a family carries the id of its citation, and a name or event carries the ids of the citations under it. The export finds a citation's original lines through these marks and patches them, as it does for names and events.
- **In an export,** an untouched citation is written with its original lines. An edited one has the changed lines rewritten in every place it stands. A citation that no longer supports a fact is left out there. A citation used for a new fact is written with the lines of its first imported copy, so that what the app has no fields for goes along. A line that points at a deleted source is not written.
- **The migration and the import must agree.** A tree imported at version 3 kept its sources as lines. The version 4 migration reads those lines with `CitationLoader`, the same code the import uses, and a test compares an upgraded tree with a fresh import of the same file. It follows `merged_record` for people merged since the import, and skips people deleted since.
- **Limits.** Repositories (where a source is kept) have no table and stay kept as written. So do a source described in place with no record of its own, and citations under notes. Only the first title, author and so on of a source record is a field. Sources are found by a plain text match, and the list shows the first 200.

### Pictures and documents

A file added to a tree is copied into the tree's `media` folder and gets a row in the tree database. It can then be attached to a person, a family, an event, a citation or a source.

| Where | What it does |
| --- | --- |
| `packages/core/src/media.ts` | Tells the kind of a file from its first 64 bytes, with the file name's ending as the fallback. Works out where a file is stored, and holds the list of kinds that may be handed to another program. No Node.js, so the page can use it too |
| `packages/db/src/media.ts` | The functions the screens use: add files, edit a file's details, attach, remove and delete, and the files of one record, of a person's page and of the whole tree |
| `apps/desktop/src/main/mediafiles.ts` | Turns a `rulz-media:` address into a file of the open tree, or refuses it. It has no Electron dependency, so unit tests run it directly |
| `apps/desktop/src/renderer/src/components/media.tsx` | The small pictures, the lists, the viewer and the list of every file |

- **Stored by content.** A file is stored as `media/<first two characters>/<SHA-256 of its contents>.<ending>`. The row holds the hash, so it needs no path, and a tree folder can be moved without touching the database.
- **A file added in the app is one row.** Adding the same file again attaches the oldest row that has its contents. Until version 6 a unique index on the hash enforced this. It is an ordinary index now, because two records of an imported GEDCOM file may name the same picture and both are kept.
- **A file in the media folder is never changed or removed by an edit.** Deleting a file from the tree deletes its row and leaves the copy. Undo, redo and a restored backup therefore always find the file a row names. Disk space is not freed; that needs the pruning rule for the change log first.
- **Two tables.** `media` holds a file: its hash, kind, size, original name, title and description, and since version 6 its origin, the path or web address an imported file gave. `media_link` says what a file is attached to. Like `citation_link`, it has one column per kind of record, each a real foreign key, and exactly one is filled. Deleting the record removes the link.
- **A file attached to nothing stays.** Unlike a citation, no trigger removes it with its last link. The list of every file can show only such files.
- **Adding files.** Each file is first copied to a temporary file in the media folder while its hash is worked out. One `Tree.transact` call then makes the rows and renames the copies into place, so several files added in one go are one undo step. A file is limited to 500 MB, and one call to 100 files.
- **A missing file is put back.** If the copy of a file has gone from the media folder, the row is shown as missing. Adding the same file again restores the copy and keeps the row with its title and attachments.
- **The `rulz-media:` scheme.** The page loads a picture from `rulz-media://file/<id>` and a small picture from `rulz-media://thumb/<id>`. The scheme is registered before the app is ready and handled by `serveMedia` in the main process. The address must have exactly that form. Anything else is refused: a query, a port, a longer path. The main process looks the id up in the open tree and reads the file its row names. The page never sends a path.
- **What the scheme serves.** `file` answers only for a picture the page can draw (JPEG, PNG, GIF, WebP, BMP, AVIF). `thumb` answers with a preview made by Windows, at most 320 pixels on its longer side, sent as PNG. For a picture it falls back to the file itself when Windows gives no preview. For a document it answers "not found" then, and Windows is asked only for kinds on the list below. Answers carry `X-Content-Type-Options: nosniff`.
- **Opening a file never runs it.** `canOpenOutside` in `packages/core/src/media.ts` is a fixed list of endings for pictures, documents, sound and film. Only those are handed to the program Windows uses for them. Any other file can only be shown in its folder.
- **The viewer uses no library.** It is one image with a CSS transform inside a clipped area. With no zoom chosen the picture is fitted to the window, also after the window is resized. The largest zoom is eight times the real size.
- **No cache of small pictures.** Windows keeps its own, so the app stores none.
- **Limits.** Copying a file blocks the window, like an import. A picture is drawn whole, with no tiles, so a scan of several hundred megapixels may be slow or fail to draw. PDF, TIFF, HEIC, sound and film are not shown in the app. The small pictures were checked on one PC only.

### Pictures and documents in GEDCOM files

A GEDCOM file names files; it does not hold them. A GEDZip file is a zip archive with a GEDCOM file and the files it names.

| Where | What it does |
| --- | --- |
| `packages/core/src/gedcom/media.ts` | Reads a media record and a description written in place into fields, and rewrites only the lines of the fields that changed (`readMediaRecord` and `patchMediaRecord`). Turns a description in place into a record for GEDCOM 7.0 |
| `packages/db/src/gedcom/medialoader.ts` | `MediaLoader`, which turns the media records and media lines of a file into rows. The import and the version 6 migration both use it |
| `packages/db/src/zip.ts` | Reads and writes zip archives with the compression that comes with Node.js. No library was added for it |
| `packages/db/src/media.ts` | Takes files from an archive, from one file the user chose, or from a folder the user picked, into rows that have none yet |

- **Two ways to name a picture.** A media record (`0 @M1@ OBJE`) with lines that point at it is the only form in GEDCOM 7.0. GEDCOM 5.5.1 also allows the description in place, under each person on a photograph (`1 OBJE` with a `2 FILE` line). Both are read. Descriptions in place that say the same in the same words become one row with several links.
- **A file the tree only knows of is a row without a hash.** `media.sha256` is empty until the file itself is given. `media.origin` keeps the path or web address the imported file gave. Until then the kind of the file is guessed from the format the GEDCOM file states or from the ending of the name.
- **Nothing is served for such a row.** The `rulz-media:` scheme answers "not found" for it, whatever its origin names, also when a file exists at that path.
- **No path from a GEDCOM file is opened.** Files reach such rows in three ways only: from the archive the GEDCOM file came in, when the path is a relative one that stays inside the archive; from one file picked in the system dialog; or from a folder picked there, which is searched by file name. When several files of one name are found, the one whose folders match the end of the origin wins, and a tie is left alone.
- **Where a line is marked and where it is not.** A media line directly under a person or a family is marked in `gedcom_record` with the id of its row, like a citation there, so that the person's page does not list it as kept text. Below that level nothing is marked: the export works out which row a line stands for. A pointer names a media record. A description in place is found by its wording, in `gedcom_media`.
- **`gedcom_media`** maps the wording of a description in place to the row it became. Like `gedcom_record` it is written by an import or a migration, never by an edit, and it is not in the change log.
- **In an export,** an untouched media record or line is written with its original lines. An edited title or note is rewritten in each place it stands. A file that was taken away from something loses its line there, and a deleted file loses its record and every pointer to it. A file added in the app is written as a new record. A file newly attached to something gets a pointer, or a copy of its description in place.
- **GEDCOM 7.0 has no description in place.** An export to 7.0 from another version turns each into a record with pointers, and the lines the app has no fields for go along into the record.
- **Left-out people.** A file attached only to people and things the export leaves out is not written, and the export counts such files.
- **File names in an export.** In a GEDCOM file written alone, an imported file keeps the line that names it as it was written. In a GEDZip file, a file the tree holds sits at the path the imported file gave when that path is relative and made of plain characters, and otherwise under `media/` with a safe name; its line names that place. A file added in the app is named that second way in a GEDCOM file written alone too.
- **The migration and the import must agree.** A tree imported at version 5 kept its media as lines. The version 6 migration reads them with `MediaLoader`, and a test compares an upgraded tree with a fresh import. Links made by the migration go after the files attached in the app. The migration takes the change-log triggers off the two media tables while it writes (`untrackChanges`) and puts them back, so the upgrade leaves nothing to undo.
- **The zip reader** reads the list of files at the end of the archive and then one entry at a time, whole or in pieces. It checks each entry's checksum, and stops when an entry gives more bytes than the limit it was called with, so a size the archive misstates does not matter. It refuses entries protected by a password or packed in a way other than stored or deflated, and archives in the ZIP64 format.
- **The zip writer** stores files from disk as they are, because pictures do not shrink, and deflates data from memory when that is smaller. An export writes to a temporary file beside the target and renames it when it is complete, so a failed export leaves no half-written file.
- **Limits.** No ZIP64: an archive holds at most 4 GB and 65,534 files. One entry is unpacked up to 500 MB, and the GEDCOM file up to 256 MB, but nothing limits the total of an archive. The folder search looks at 50,000 files and 12 folders deep at most and blocks the window. Only the first file of a media record that names several is the file. Media under a note, an association, a submitter or a name stays kept as written. No real export and no GEDZip file from another program has been tried.

### Places and the gazetteer

An event keeps its place as the text the user typed. A gazetteer is a list of places with their coordinates. Linking a place of a tree to an entry of the gazetteer says where it lies.

| File | Role |
| --- | --- |
| `packages/core/src/place.ts` | Folds a name for comparing, reads what was typed into a name and its regions, weighs the entries found, and writes an entry out as a place |
| `packages/db/src/schema/008-places.ts` | The `place` table |
| `packages/db/src/places.ts` | The places of a tree: listing them, linking and unlinking, and the tree's own suggestions |
| `packages/db/src/gazetteer.ts` | Builds the gazetteer file from GeoNames' lists, and searches it |
| `apps/desktop/src/main/gazetteer.ts` | The download: which files, the limits, and the swap of the old list for the new |
| `apps/desktop/src/renderer/src/components/places.tsx` | The place field with its offers, and the "Places" window |

- **The link belongs to the text.** `place.text` is unique without regard to the case of the letters A to Z, and an event is matched to it by `event.place_text`. There is no place column on the event. Every event with the same text shares one link, an event whose place is retyped follows its new text, and editing, merging and undo need no code for places.
- **A row is made only when the user links a text.** It holds the GeoNames number and a copy of the entry's name and coordinates, so the tree does not need the gazetteer. The migration writes no rows.
- **The gazetteer is not part of a tree.** It is one SQLite file, `gazetteer\geonames.db` in the app's profile folder, opened read-only. It has a `place` table, the names of countries and their divisions, and `place_name`: every name of every place, folded, in the order of the alphabet.
- **A search is a range of that index.** The names that start with what was typed lie together, so no full-text index is needed. The best by number of people are weighed, once for the world and once for the countries of the region priority, so that a village there is not crowded out. Text after a comma is compared with each candidate's county, state and country.
- **Folding** takes away case, accents and punctuation, and writes letters such as "ß" and "ø" in plain ones. Only a place's names in Latin letters are kept.
- **When a whole text finds nothing,** the text after its first comma is tried, up to three times, because many places in family trees start with a ward, a church or a street. A county or a state found only this way is not offered with a button in the "Places" window.
- **What is downloaded:** three lists of names (countries, states and provinces, counties), the full list of each country of the region priority, and `cities500.zip` for the rest of the world. Of the country lists only two of GeoNames' classes are kept: places where people live, and countries with their divisions.
- **What the download refuses:** a file larger than its limit, announced or not; an answer that points to another address; a download from which nothing arrives for a minute; an archive with a wrong checksum; a line of more than 100,000 characters; and a result with too few places or with a list of names cut short. GeoNames publishes no checksums of its files, so that the files are its own rests on the HTTPS connection.
- **The build runs in the main process, a piece at a time.** Each piece of an archive is unpacked, read and written, and then other work gets its turn. The new file is built beside the old one and renamed into place when it is complete. If the app is stopped in the middle of that, the next start puts the old one back.
- **The page asks for one thing at a time.** The list of a tree's places comes without gazetteer entries; the window asks for the entry of each place in its own call, because a search with a region takes up to 60 ms.
- **The fetch is handed in.** `GazetteerService` takes the function that fetches as an argument: Electron's `net.fetch` in the app, a function that serves sample files in the tests.
- **GEDCOM is left alone.** A link is not written to a file. Coordinates a file gives under a place stay lines kept as written.
- **Limits.** The six countries are fixed in the code. Texts that differ only in the case of a letter outside A to Z are two places. A place text of more than 500 characters can be listed but not linked.

### Data packs

A data pack is an open dataset the user chooses, built into its own SQLite file on their PC. The design is in the [Phase 5 breakdown of the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#phase-5-breakdown).

| File | What it does |
| --- | --- |
| `packages/db/src/pack.ts` | The pack file: `PackWriter` and `PackReader`, the source's columns as its header gives them, an indexed year, and an FTS5 index over names and places |
| `packages/connectors/src/sources/open-archives/pack.ts` | Turns a row of an Open Archives dump into one record per person whose name fits, keyed `archive:identifier/_SLOT`, with the live search's address |
| `apps/desktop/src/main/packs.ts` | `PackManager`: the packs folder and its marker file, install, swap, cancel, remove, and the sweep at start |
| `apps/desktop/src/main/packbuild.ts`, `packbuild.worker.ts` | The build, in a worker thread |
| `apps/desktop/src/main/packsearch.ts`, `packsearch.worker.ts` | The search, in a second worker thread that holds one read-only connection per pack |
| `packages/connectors/src/sources/open-archives/catalogue.ts` | Reads Open Archives' catalogue (CC0 archives only) and an archive's page for its CSV files and licence links |
| `apps/desktop/src/main/packoffers.ts` | `PackOffers`: the list of archives, one archive described (page and file sizes, held 15 minutes), and install from that description only |
| `packages/connectors/src/sources/nara-1950-census/census.ts` | The 1950 census bucket's listing and one state's metadata file: path checks, limits, and the image address built from the app's own bucket constant |
| `apps/desktop/src/main/censusoffers.ts` | The bucket's list of states, and install from a listing held 15 minutes |
| `apps/desktop/src/main/censuspages.ts` | `CensusService`: browsing a census pack, one page image on demand (never stored), and the citation of the page last served |

- **Never attached.** A pack is opened `readonly` and `fileMustExist` on its own connection, never through the tree's database code, and never written once built.
- **Every query is bounded.** `better-sqlite3` cannot interrupt a query, and ending a worker waits for the query under way, so every pack query has a limit and calls a function that throws as soon as a shared stop flag is set.
- **Stage, check, switch.** A pack is built as `<id>.pack.new`, checked, and swapped in while searches of it wait and the search worker has let go of the old file; on any failure the old pack is put back. A `job.lock` marks a job under way.
- **Only its own files.** The manager works only in a folder that holds its marker file, touches only names it makes, and never follows or deletes a link.
- **Identity and route.** In the record search a pack is the route `pack:<id>`; what is kept or cited from it is kept under the source it came from (`open-archives`), so that a record is one source whether it was found in a pack or online.
- **One record, two keys.** A live result is keyed `archive:identifier/<pid>`, a pack result `archive:identifier/_SLOT`. A result's own mark counts first; without one, a mark of the same record in the other form counts for that person, kept winning (`recordmarks.ts`).
- **Each kind its own builder.** A pack kind names its build and its space factor: Open Archives packs are records searched by name; a 1950 census pack is one row per enumeration district, browsed by county through bounded `distinct`, `list` and `get` reads, and never a route of the person search.
- **One pack generation.** The manager raises a pack's generation when it is replaced or removed. Every census district reference carries it, and a reference of another generation is refused, so a page image or citation never mixes two versions of a pack.
- **What was shown is what is installed.** The window passes only an archive's code; the main process installs from the description it holds, and the manager checks each file's length and ETag on the download.

## The timeline and the map

| File | Role |
| --- | --- |
| `packages/core/src/life.ts` | A person's age at an event, as a range of whole years, and its wording |
| `packages/core/src/map.ts` | Gathers events into marks, groups marks that lie near each other, and finds the frame a set of marks needs |
| `packages/db/src/life.ts` | `getPersonLife`: reads a life in one transaction |
| `apps/desktop/src/renderer/src/components/life.tsx` | The timeline and the map on a person's page |
| `apps/desktop/src/renderer/src/assets/world.json` | The outlines, as TopoJSON |
| `tools/build-map.mjs` | Builds the outlines from Natural Earth's files |

- **One call.** The page asks for a life with `getPersonLife`. It returns the person's own events, the events of their couples, and the births and deaths of close relatives, each with its linked place and the person's age.
- **A life runs from the first day the birth can mean to the last day the death can mean.** Where one is not known, that side is open. A relative's event is left out only when its whole date lies before the life or after it. An event without a date is never guessed into place.
- **No tiles and no request.** The outlines are a file of the app, 618 KB, loaded when a map is first shown. They are drawn in SVG with `d3-geo`, which stays within the content security policy.
- **Two sets of outlines in one file.** Countries come from Natural Earth's 1:50 million set. Seven countries come from the states and provinces of its 1:10 million set and are left out of the country layer. The build keeps 30% of the points.
- **The projection follows the frame.** A frame up to 110 degrees wide and not beyond 78 degrees of latitude is drawn in Mercator; a wider or more northerly one in Equal Earth.
- **The frame goes the short way round the earth,** so places on both sides of the 180th meridian are framed together. One place alone gets a frame about the size of a state.
- **Marks more than 700 km apart form groups,** and the map can show one group.
- **A mark is known by its point,** not by its number, so an edit of the tree does not move a selection to another place.
- **Limits.** The choice of projection has no unit test; the end-to-end test covers a wide frame and a narrow one. A border between a divided country and its neighbour is drawn twice. A mark cannot be reached with the keyboard; the list under the map has a button for each.

## Planned: the optional AI assistant

Phase 4b adds an optional mode in which Claude proposes record matches. The package `packages/ai` holds the rules since 2026-11-14: `people.ts` reads the tree for the tools (nobody who may be living, no free text of the user), `record.ts` makes the form a record is passed on in, for a source whose manifest has `mayShareWithAi`, `quote.ts` looks a quote up in that form, `proposal.ts` checks a whole proposal, `tools.ts` names the eight tools and what each takes, and `query.ts` holds the limits on what may be asked of a source. The tools run in the main process, in `aisession.ts`: a session the user starts, bounded in its people, its sources, its count of questions and its time, which hands a question to the app's own search (`searchForAi` in `records.ts`) and writes every call to an activity log in `app.db` (`aiactivity.ts` in `packages/db`). Since part 4b.3 the page can turn the assistant on, start and stop a session and follow it (`aiassistant.tsx`), through eleven functions of the contract, none of which calls a tool. Since part 4b.4 an AI app reaches a session through the bridge (`apps/desktop/src/bridge`, built into one file by `scripts/connector.mjs`): a local tool server the AI app starts, which hands each call over a named pipe to `aibridge.ts` in the main process and from there to the session. The main process listens only while a session is under way, under a new name and with a new key each time, both written to `ai-connector.json` in the app's data folder; each side proves that it holds the key (`bridge/protocol.ts`). The bridge takes its list of tools from `packages/ai/src/toolspec.json`, which a test holds against the code. What an AI proposes is held in memory with the record as it was given, and listed in the inbox; a request that names a proposal acts on that reading (`useProposals` in `records.ts`). A proposed record that is kept stores what the AI said of it in `record_mark.ai_json` (schema version 11), and `keptopinion.ts` puts it through the check of a proposal again whenever it is read back. The tools can read the tree, search through the connectors and file a proposal for the user. None of them can edit the tree, read a file or fetch a URL. Since part 4b.6 a session can instead be run by the app itself (route C): `aiapi.ts` calls Anthropic's Messages API with the user's key through `@anthropic-ai/sdk`, in a loop written by hand that checks a cost cap before each request and sends every tool call through the session's own door, bound to the run; the key is kept with `safeStorage`, and the fetch it uses refuses any address but Anthropic's. Prices are in `packages/ai/src/prices.ts`. The user's own Claude app will reach these tools through a small local tool server (MCP) that forwards each call to the running app. See the [Roadmap](Roadmap#the-optional-ai-assistant-phase-4b) and [section 7 of the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#7-ai-assistant-optional).

## Data-source connectors

Every source has a **manifest**, validated when the app starts. It records:

- the access tier: live API, downloadable dataset, or link-only;
- how to authenticate: nothing, an API key, or OAuth 2 with PKCE;
- the rate limit, and whether the source published it or the project chose it;
- any monthly or daily quota;
- how long results may be cached, and whether images may be stored;
- the credit line to show beside results, and the terms URL;
- the date the terms were last checked.

One shared HTTP client (`packages/connectors/src/http.ts`) reads these values and enforces them, so a connector cannot exceed what its source permits. See [Data Sources](Data-Sources) for the sources defined so far.

### The record search

| File | Role |
| --- | --- |
| `packages/core/src/records.ts` | The shapes: what is asked (`PersonQuery`), a page of results, and one result (`ExternalRecord`) |
| `packages/connectors/src/http.ts` | The client: one address per source, HTTPS, no cookies, the rate limit, the pause a source asks for |
| `packages/connectors/src/sources/wikitree/search.ts` | The search for a person at WikiTree |
| `packages/connectors/src/sources/open-archives/search.ts` | The search for a person in the records Open Archives indexes |
| `packages/connectors/src/sources/wikidata/search.ts` | The search for a person at Wikidata, as one question to its Query Service |
| `packages/connectors/src/sources/loc/search.ts` | The search for words in the newspaper pages of the Library of Congress |
| `packages/connectors/src/sources/internet-archive/search.ts` | The search for words in what is written about the books of the Internet Archive |
| `packages/connectors/src/sources/nara-catalog/search.ts` | The search for words in the catalog of the US National Archives |
| `packages/connectors/src/sources/papers-past/search.ts` | The search for words in Papers Past, through DigitalNZ. A hit is kept only with an https address on Papers Past |
| `packages/connectors/src/sources/trove/search.ts` | The search for words in Trove’s newspapers, paged with cursors kept in memory; the article’s address is built by the app |
| `packages/connectors/src/links.ts` | Builds the search address for a site the app never fetches. It does not import the client |
| `apps/desktop/src/main/records.ts` | The rules: the notice, living people, one search per source at a time, and which results may be attached |
| `apps/desktop/src/renderer/src/components/records.tsx` | The search window |
| `apps/desktop/src/main/recordrun.ts` | The search for several people in one go: who is asked for, the start, one line of questions for each source, the end |
| `apps/desktop/src/renderer/src/components/recordrun.tsx` | Its window |

- **Nothing is sent without a press,** and never for a person who may be living. The main process decides both, whatever the page asks. The rule is looked at again just before a request goes out.
- **Two kinds of search.** A connector offers `searchPersons`, `searchTexts`, or both, and a result is a person, a record of an event that names a person in a role, or a text. The rules are the same for both kinds and are kept in one place (`#search` in `main/records.ts`).
- **The form and the notice say what each source is sent,** from one list in the main process (`ASKS`). A source that is not in the list is not offered.
- **The notice has a number.** An agreement to an earlier wording does not count.
- **What the client knows about a host outlasts the app:** until when it must be left alone, and when it was last asked. It is kept with the app's settings and is not trusted when read: a pause ends a day from now at the latest. A source that names its own pause is left alone for that long when it answers "too many requests", "forbidden", or with a web page in place of an answer.
- **A key of the user's own.** A source that needs one names the header it goes in. The key is typed into the window once and handed to the main process, which has Windows encrypt it for the user's account (Electron `safeStorage`) and keeps that in the app's settings. No call hands the key back to a page. The HTTP client asks for it just before a request, sends it in the header, and keeps it nowhere; a connector never sees it. When the PC cannot encrypt, no key is saved. Since part 5.4 the client is told one of three things: no key saved, the key, or a key that is saved and cannot be read. A source whose key is optional (Papers Past) is asked without a header when none is saved, and refused when a saved key cannot be read, never asked without it then. Requests without a key keep their own pause, their own turns and their own daily count (200 on this PC), apart from those with a key, since the allowance without a key is shared by every user of the source.
- **Cite, never quote** (`citeOnly` in a manifest). For Papers Past and Trove a citation is built from an allow-list: the heading, the newspaper, the date, the page and the link, with no text. The snippet a result may carry (`excerpt`) is for the window only; `keptFormOf` drops it before any record is stored.
- **A count of the month.** For a source that allows so many requests a month, the client counts every request that goes out, keeps the count in the settings, and stops at nine tenths. It does not ask when it cannot keep count, takes a count it cannot read for a month that is used up, and never goes back to an earlier month.
- **A source whose terms bar keeping what it returns** (`mayStoreText: false` in its manifest) gets no cache, and a citation of its result holds the identifier and the address only.
- **No living people of others.** A connector leaves out a result that may be a living person and counts it. The span is the tree's own, 110 years (`isLongAgo` in `packages/core/src/records.ts`): an event must lie more than that far back on whatever day of its year it was, and a birth counts by the last year it can lie in.
- **Nothing typed is a command to a source.** Quotes, brackets and the other signs of a query language are taken out before words are sent.
- **A session of its own.** The search asks through an Electron session that lives in memory only, so no cookie and no answer reaches the disk.
- **Everything a source sends is untrusted.** Texts are shown as text and cut short; the link of a result is made by the app and lies on the source's site.
- **Attaching writes only what the main process read.** The page sends the person, the source and the key of a result. The main process keeps the results it showed since the tree was opened, each with the person it was shown for, and cites one of those: its address must be https and on the site of the source.
- **Kept or turned down: one table of the tree** (`record_mark`, `packages/db/src/recordmarks.ts`). A row is for one person and one result of one source. A kept row holds the record as a connector made it, as JSON, and when it was read; a row for a result that was turned down holds its title and address. The table is part of the change log, so a mark is one Undo step, a tree in which only marks changed is backed up, and a deleted person's marks come back with the person. It is not written to GEDCOM.
- **What a row holds is not trusted when it is read back** (`apps/desktop/src/main/keptrecord.ts`). A tree's folder can come from anywhere. A kept record must have the shape of a record and name the source and the key of its row; every text is cleaned again; the address must be https and on the site of the source; the moment it was read must be one. The line it is shown under is the title of the checked record. Of a source with `mayStoreText: false` nothing but the identifier is used, and the connector makes the address from it (`recordUrl`).
- **The page says which copy it means,** the one a search showed or the one the tree keeps (`from`), and the main process reads that copy itself. A result is kept only from what a search showed for that person.
- **A search for several people is a run in the main process** (`RecordRun`). There is no channel from the main process to the page, so the page asks twice a second how the run stands and is given what changed since it last asked. A run is in memory only and writes nothing into the tree.
- **A run starts from the list the page was given.** The list carries a stamp, a hash of who is asked for and what is sent for each. A start with a stamp the tree no longer gives is refused. The main process makes the list and the questions itself; the page supplies the person, the number of generations, the sources and the stamp.
- **Every question of a run goes through one entry of the search service** (`searchOnce`), which refuses a source that is not one a run may ask (`RECORD_RUN_SOURCE_IDS`), and looks at the person again when the request's turn has come: the notice, still in the tree, not living, the name and years as the list had them.
- **One line of questions for each source,** one person after the other, at least a second after the last request to that source. No question is asked twice. A source that asks for a pause, has no key, or fails twice in a row is left for the rest of the run; a lost connection ends the run.
- **A run ends with what it belongs to:** a call to stop it, another run, the tree closing or being replaced by a backup, and the page loading again or its process ending (`did-start-navigation` and `render-process-gone` in `main/index.ts`). An answer that comes after the end is dropped.
- **The results of one answer stand by their label** (`byFit` in `main/records.ts`): fits well, may fit, little to go by, does not fit, and within one label as the source gave them. The main process orders them where it gives the labels, so both search windows show the same order. Pages of "More results" are each ordered by themselves.
- **A result is remembered by person, source and key,** so a record found for two people is a result of each. At most 5,000 are remembered, the oldest going first; a full run brings 2,520.
- **A search link opened in the browser counts as sending.** It needs the notice agreed and is refused for a person who may be living. Only an https address is handed to the browser.
- **The address in GEDCOM** is the first `WWW` line under a citation's `DATA` line (`_WWW` in a new line of a 7.0 file), and the day is a line `_RULZ_ACCESSED`. An untouched import exports line for line.

## Build and packaging

- **Build:** `electron-vite` produces three bundles in `apps/desktop/out`: main (ES module), preload (one CommonJS file, as the sandbox requires) and renderer.
- **Installer:** `electron-builder` produces an NSIS installer for 64-bit Windows. The app code is packed into an `asar` archive; the SQLite binary is kept outside it, because native binaries cannot load from inside the archive.
- **Signing:** none. The app is released on GitHub only (decided 2026-11-15), and the installer stays unsigned for now (decided 2026-11-16).
- **Releases:** a pushed tag `v<version>` runs [`release.yml`](https://github.com/speedyrulz/rulz-kinspora/blob/main/.github/workflows/release.yml). It checks the tag against both `package.json` versions, takes that version's section of `docs/RELEASE-NOTES.md` (and stops if there is none), creates the draft release for the tag, builds the installer and uploads it with its `.blockmap` and `latest.yml` to that draft, checks that exactly one release for the tag holds all three, then publishes it. Creating the draft first matters: electron-builder uploads in parallel, and each upload that finds no release makes its own.
- **Updates** (`apps/desktop/src/main/updates.ts`): at start, unless turned off, and on "Check now", the app reads `latest.yml` of the latest release, following redirects to `github.com` and `*.githubusercontent.com` only. "Update now" downloads `RulZ-Kinspora-Setup-<version>.exe` of that tag into a new temporary folder, with a size cap and an idle timeout, and checks its SHA-512 against `latest.yml`. It waits while an import, a pack install, an AI session, a place-list download or a record run is under way and refuses new ones, hashes the file again from disk, backs up the open tree (a failed backup stops it), writes a marker, starts the installer with `--updated /S --force-run` and quits; the installer reopens the app, and the next start reads the marker to say whether the update went in. Only a copy installed under `%LOCALAPPDATA%\Programs` with its uninstaller beside it runs the installer; any other build stops once the file is verified. The page can only ask to check, install, cancel or acknowledge; it never passes an address or a file.

## Decisions worth knowing

| Decision | Reason |
| --- | --- |
| TypeScript 6.0, not 7 | `typescript-eslint` does not support TypeScript 7 yet |
| Electron version pinned exactly | `electron-builder` requires an exact version, and the runtime should change only on purpose |
| pnpm hoisted `node_modules` | `electron-builder` finds production dependencies reliably in a flat layout |
| No native rebuild step | `better-sqlite3` 13 uses N-API binaries that run unchanged in Electron |
| Prefer a slightly older dependency over a release published in the last few days | pnpm holds back very new releases as a supply-chain precaution; the project keeps that check on |
