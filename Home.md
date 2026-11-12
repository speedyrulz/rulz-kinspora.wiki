# RulZ Ancestry

A Windows desktop app for building a family tree and researching it with free data sources. Everything is stored on your own PC. There is no account, no subscription and no server.

> **Status: early development, Phase 1 in progress.** Parts 1a, 1b and 1c were completed on 2026-11-11. You can create a family tree, add and edit people with their names, events, parents, partners and children, search the tree by name, and undo or redo every change. The app backs the tree up when it closes. You can bring in a tree from Ancestry or another program as a GEDCOM file, and write a tree out as one. Charts (part 1d) are next. There is no record search yet. See the [Roadmap](Roadmap).

## What it is for

The goal is functionality similar to ancestry.com, using only free sources:

- **Family tree:** people, families, events, sources, photos and documents, with pedigree, descendant and fan charts.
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
- **Nothing in the file is dropped.** Details the app has no screens for yet, such as sources, notes and pictures, are kept exactly as written and go back into an export.
- **After the import** the app says how many people, families and events it read, and lists by line number anything in the file it had to repair.
- **To write a tree out,** use Export on the tree screen. People who may be living are left out unless you choose to include everyone.
- **Pictures and documents are not copied.** A GEDCOM file holds only their names or links. GEDZip files (`.gdz`) are not read yet; unzip one and import the `.ged` file inside it.

The import has been tested on files written the way Ancestry writes its exports, including one with 10,000 people. It has not yet been tried on a real export from Ancestry or any other program.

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
