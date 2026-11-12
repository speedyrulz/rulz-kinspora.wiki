# RulZ Ancestry

A Windows desktop app for building a family tree and researching it with free data sources. Everything is stored on your own PC. There is no account, no subscription and no server.

> **Status: early development, Phase 1 in progress.** Parts 1a and 1b were completed on 2026-11-11. You can create a family tree, add and edit people with their names, events, parents, partners and children, search the tree by name, and undo or redo every change. The app backs the tree up when it closes. Importing and exporting GEDCOM files (part 1c) and charts (part 1d) are next. There is no record search yet. See the [Roadmap](Roadmap).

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
