# RulZ Ancestry

A Windows desktop app for building a family tree and researching it with free data sources. Everything is stored on your own PC. There is no account, no subscription and no server.

> **Status: early development. Phase 1 is built with one check open, and Phase 2 has started.** You can create a family tree, add and edit people with their names, events, parents, partners and children, search the tree by name, and undo or redo every change. The app backs the tree up when it closes. You can bring in a tree from Ancestry or another program as a GEDCOM file, and write a tree out as one. You can draw four kinds of chart, ask how two people are related, and find and merge people who were entered twice. Since 2026-11-12 you can record the sources a tree rests on and say which names and events each one supports. The open check of Phase 1 is to try the import on a real export from Ancestry. Pictures and documents (part 2b) are next. There is no record search yet. See the [Roadmap](Roadmap).

## What it is for

The goal is functionality similar to ancestry.com, using only free sources:

- **Family tree:** people, families, events, sources, photos and documents, with pedigree, descendant, hourglass and fan charts.
- **GEDCOM:** import and export of the standard family-tree file format, so a tree can be moved in from Ancestry or other programs and back out again.
- **Record search:** one search form across free services such as WikiTree, the Library of Congress newspaper archive and the US National Archives.
- **Hints:** suggested matches for people in your tree, which you accept or reject. Nothing is merged automatically.
- **AI assistant (optional, planned):** Claude suggests record matches with written reasons, and you confirm or reject each one. It works through your own Claude app or your own API key, and it is off by default.
- **Privacy:** tree and DNA data stay on your PC. Living people are hidden in exports by default. No telemetry. The one exception is the optional AI assistant: while it is on, details of the people being researched are sent to Anthropic.

## What it cannot do

- **It cannot match Ancestry's record search.** No free source lets an outside app search a collection that large. For many records, especially US census records before 1940, the app opens a prefilled search on a free website in your browser instead of showing results itself.
- **No DNA testing.** Later versions will analyse raw DNA files you already have, on your own PC.
- **No online sharing.** There is no hosted service. Collaboration happens through existing free sites such as WikiTree.

See [Data Sources](Data-Sources) for exactly which sources are used and how.

## Installing

There is no published release yet. To try the current build, follow [Development](Development).

## Where a tree is stored

A tree is a folder holding the tree file, `tree.db`, and a `backups` folder. By default the app makes it in `Documents\RulZ Ancestry`; you can pick another folder when you create the tree. To move a tree, close it, move its folder in File Explorer, and open it again with "Open a tree folder".

Backups are kept on the same disk as the tree. They protect against mistakes and a damaged file, not against losing the disk, so copy the tree folder somewhere else as well.

## Moving a tree in from another program

GEDCOM is the file format family tree programs use to pass a tree to one another. The app reads versions 5.5.1 and 7.0 and writes both.

- **To bring a tree in,** export it from the other program as a GEDCOM file (`.ged`), then use "Bring in a tree from another program" on the start screen. The app makes a new tree from the file and does not change the file.
- **Nothing in the file is dropped.** Details the app has no screens for yet, such as notes and pictures, are kept exactly as written and go back into an export.
- **After the import** the app says how many people, families, events and sources it read, and lists by line number anything in the file it had to repair.
- **To write a tree out,** use Export on the tree screen. People who may be living are left out unless you choose to include everyone.
- **Pictures and documents are not copied.** A GEDCOM file holds only their names or links. GEDZip files (`.gdz`) are not read yet; unzip one and import the `.ged` file inside it.

The import has been tested on files written the way Ancestry writes its exports, including one with 10,000 people. It has not yet been tried on a real export from Ancestry or any other program.

## Charts, relationships and duplicates

- **Charts.** "Chart" on a person's page draws their ancestors, their descendants, both (an hourglass), or a fan of ancestors. You choose the number of generations, zoom, and drag to move. Click a person to put them at the centre; click the person at the centre to open their details.
- **Relationships.** "Relationship" on a person's page says how anyone else in the tree is related to them, for example "second cousin once removed", "half-sister" or "father-in-law". It lists the people in between and says when two people are related in more than one way.
- **Duplicates.** "Duplicates" on the tree screen lists the people most likely to be in the tree twice, each pair with a score from 50 to 100 and the reasons.
- **Merge.** Nothing is merged until you compare two records side by side and choose which to keep. A merge keeps everything both records had and drops only exact repeats, so you delete the wrong version of a fact afterwards. One Undo separates the two again. A pair can instead be marked as different people, and is then not offered again.

The duplicate scores were set by hand and have not been checked against a real tree, so treat the list as suggestions. Charts cannot be printed or saved yet.

## Sources

On this page a source means something a tree cites, such as a census. The outside services the app gets data from are a different subject, described under [Data Sources](Data-Sources).

- **A source** is where information comes from: a census, a register, a certificate, a book. "Sources" on the tree screen lists them all, with how often each is cited.
- **A citation** is one place in a source, with what it says there, how far it can be trusted, and a note. "Sources" beside a name or an event on a person's page lists the citations that fact rests on, and adds, edits and removes them.
- **One citation can support several facts.** One census entry gives a name, a year of birth and a residence. It is entered once, and an edit changes it for all of them.
- **A citation goes when the last fact it supports goes.** Deleting a source deletes its citations, after the app has said how many there are. Undo brings them back in both cases.
- **Sources in a GEDCOM file** are read into these screens and written back.
- **A tree imported by an earlier build is upgraded when it is opened.** A copy of it is put in its backups folder first. An earlier build cannot open the upgraded tree.

Where a source is kept (an archive, a website) and the web address of a record have no fields of their own yet. Two sources cannot be merged.

## Pages

| Page | Contents |
| --- | --- |
| [Roadmap](Roadmap) | The phases, what each delivers, current status, and what is waiting on outside parties |
| [Architecture](Architecture) | How the app is put together, its security settings and where data is stored |
| [Data Sources](Data-Sources) | Every source, how it is accessed, and its limits |
| [Development](Development) | Building, testing and contributing |
| [Changelog](Changelog) | What changed with each push |

The full project plan is in [docs/PLAN.md](https://github.com/speedyrulz/rulz-ancestry/blob/main/docs/PLAN.md).

## License

MIT. See [LICENSE](https://github.com/speedyrulz/rulz-ancestry/blob/main/LICENSE).
