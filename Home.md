# RulZ Ancestry

A Windows desktop app for building a family tree and researching it with free data sources. Everything is stored on your own PC. There is no account, no subscription and no server.

> **Status: early development. Phase 1 is built with one check open, and Phase 2 has started.** You can create a family tree, add and edit people with their names, events, parents, partners and children, search the tree by name, and undo or redo every change. The app backs the tree up when it closes. You can bring in a tree from Ancestry or another program as a GEDCOM file, and write a tree out as one. You can draw four kinds of chart, ask how two people are related, and find and merge people who were entered twice. Since 2026-11-12 you can record the sources a tree rests on and say which names and events each one supports, and you can attach pictures and documents to people, events, families, citations and sources and look at a picture at full size. The open check of Phase 1 is to try the import on a real export from Ancestry. Reading and writing pictures in GEDCOM files (part 2c) is next. There is no record search yet. See the [Roadmap](Roadmap).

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

A tree is a folder holding the tree file, `tree.db`, a `backups` folder and, once a picture or document has been added, a `media` folder. By default the app makes it in `Documents\RulZ Ancestry`; you can pick another folder when you create the tree. To move a tree, close it, move its folder in File Explorer, and open it again with "Open a tree folder".

Backups are kept on the same disk as the tree. They protect against mistakes and a damaged file, not against losing the disk. **They hold the tree's data, not its pictures and documents.** To keep a tree safe, copy the whole tree folder somewhere else.

## Moving a tree in from another program

GEDCOM is the file format family tree programs use to pass a tree to one another. The app reads versions 5.5.1 and 7.0 and writes both.

- **To bring a tree in,** export it from the other program as a GEDCOM file (`.ged`), then use "Bring in a tree from another program" on the start screen. The app makes a new tree from the file and does not change the file.
- **Nothing in the file is dropped.** Details the app has no screens for yet, such as notes and the pictures a file names, are kept exactly as written and go back into an export.
- **After the import** the app says how many people, families, events and sources it read, and lists by line number anything in the file it had to repair.
- **To write a tree out,** use Export on the tree screen. People who may be living are left out unless you choose to include everyone.
- **An import does not copy pictures and documents.** A GEDCOM file holds only their names or links, and the app does not show them yet. GEDZip files (`.gdz`) are not read yet; unzip one and import the `.ged` file inside it.
- **An export does not mention the files added in the app.** The export says how many it left out. Both points are the subject of part 2c.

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

## Pictures and documents

- **Adding a file copies it into the tree.** The copy goes into the tree's `media` folder; the file you chose stays where it was. The same file added twice is kept once.
- **A file can be attached** to a person, a family, an event, a citation or a source, and to several of them. A scan of a register page belongs with the citation of that page.
- **Where to add one.** "Add pictures or documents" on a person's page, "Files" beside an event or for a family, the form of a citation, and a source's page. You pick one file or many in the Windows dialog.
- **A person's page** has a "Pictures and documents" section. It shows everything attached on the page as small pictures, each with a line saying what it belongs to.
- **The viewer** shows a picture fitted to the window. It zooms with the buttons, the mouse wheel, the keyboard or a double-click, up to the picture's real size and on to eight times that. Drag to move. It also holds the file's title and description and lists what the file is attached to.
- **"Media"** on the tree screen lists every file in the tree, finds one by title, description or file name, and can show only the files attached to nothing.
- **Other files** (PDF, TIFF, text, sound, film) are kept in the tree and opened in the program Windows uses for them. The app shows JPEG, PNG, GIF, WebP, BMP and AVIF pictures itself.
- **A file that could run is never opened from the app.** It is kept, and shown in its folder.
- **Limits.** 500 MB for one file, and 100 files at a time.

Three things to know:

- **Deleting a file from the tree leaves its copy on the disk,** so that Undo can bring it back. The app does not free that space yet.
- **Backups do not hold these files.** Copy the whole tree folder to keep them safe.
- **The first time this build opens an older tree it upgrades it,** after putting a copy in the tree's backups folder. An earlier build cannot open the upgraded tree.

A file already in the tree can be attached to something else only by choosing the same file again. Files cannot be dragged into the window. A person has no portrait yet. So far the viewer has been tried with generated test pictures only, not with real photographs or scans.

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
