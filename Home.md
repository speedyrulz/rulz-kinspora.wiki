# RulZ Kinspora

The app was called RulZ Ancestry until 2026-11-15. The repository was renamed to `speedyrulz/rulz-kinspora` the same day; GitHub forwards the old address.

A Windows desktop app for building a family tree and researching it with free data sources. Everything is stored on your own PC. There is no account, no subscription and no server.

> **Status: early development. Phase 1 is built with one check open, Phases 2 to 5 are complete, and Phase 6 is done: [0.9.0](https://github.com/speedyrulz/rulz-kinspora/releases/tag/v0.9.0) is the first release on GitHub.** You can create a family tree, add and edit people with their names, events, parents, partners and children, search the tree by name, and undo or redo every change. The app backs the tree up when it closes. You can bring in a tree from Ancestry or another program as a GEDCOM file, and write a tree out as one. You can draw four kinds of chart, ask how two people are related, and find and merge people who were entered twice. Since 2026-11-12 you can record the sources a tree rests on and say which names and events each one supports, and you can attach pictures and documents to people, events, families, citations and sources and look at a picture at full size. The pictures and documents a GEDCOM file names are read and written, and a GEDZip file takes the files themselves along. A real export from Ancestry was tried on 2026-11-13: 162 people, imported with nothing to report and written out again line for line. A large real export has not been tried. Since 2026-11-13 a person, an event and a source can each carry a note, and the notes of a GEDCOM file are read and written. Since later that day the app offers places while you type, and can link each place of a tree to where it lies on the map, from a list of the world's places that it downloads when you ask. Since later still that day a person's page tells their life as a timeline, with their age at each event, and marks its places on a map. Since the evening of that day the app can search WikiTree for a person of your tree and attach a result to the person as a source with one click; it opens a search at Find a Grave or FamilySearch in your browser, and a page you find there becomes a source when you paste its address. Since 2026-11-13 it also searches the newspapers of the Library of Congress and the books of the Internet Archive for words, such as the person's name. Since 2026-11-14 each result that is a person, or a record that names one, says how well it fits the person of your tree: "Fits well", "May fit" or "Does not fit", with what agrees and what speaks against it. Since later that day a result can be set beside the person, and the dates and places you tick are taken over into the tree, with the record cited as their source. Since later still that day a result can be kept in an inbox to look at later, or turned down for a person, so that a later search for them leaves it out. Since the afternoon of that day one press searches WikiTree and Open Archives for a person and their direct ancestors, after listing who is asked for and what is sent for each. Since 2026-11-15 the app has the machinery for data packs, open datasets searched on your PC with no internet, and a window that lists them. Since later that day you can choose an archive of Open Archives there and install it as a pack; a record found both in a pack and online counts as one. You can also install a state of the 1950 US census, browse its districts, and view and cite a census page. Since the evening of that day the words search also asks the newspapers of Papers Past (New Zealand), without a key or with a free key of your own, and of Trove (Australia), with your own key; a citation of an article keeps its heading, newspaper, date, page and link, never its text. A link opens a search at Geni. Since the night of that day the app is called RulZ Kinspora, keeps the settings, trees and packs of the old name, and wears the RulZ logo and colours; a person's page can make a family group sheet, saved as a PDF or a web page or printed, in which a living person shows only as "Living" unless you ask for them, and it says why someone is taken to be living. Since 2026-11-16 the four charts can be saved as a picture or a PDF, or printed, a person's page makes an Ahnentafel, a numbered list of their ancestors, and the app says when a newer version is on GitHub and links to it, without downloading anything. Since later that day the app can be used with the keyboard alone and with a screen reader, in Windows high contrast and with text at 200%, and each chart has a text outline. Since the evening of that day it wears the look of the RulZ design guide, dark by default with a light theme to switch to. Since later that evening it has help built in and a privacy statement, and it installs a new version with one click; 0.9.0 is the first release. See the [Roadmap](Roadmap).

## What it is for

The goal is functionality similar to ancestry.com, using only free sources:

- **Family tree:** people, families, events, sources, photos and documents, with pedigree, descendant, hourglass and fan charts.
- **GEDCOM:** import and export of the standard family-tree file format, so a tree can be moved in from Ancestry or other programs and back out again.
- **Record search:** one search form across free services such as WikiTree, the Library of Congress newspaper archive and the US National Archives. Built so far: WikiTree, the records of Dutch and Belgian archives at Open Archives, Wikidata, the newspapers of the Library of Congress, the books of the Internet Archive, the catalog of the US National Archives (with a free key of your own), and links that open a search at Find a Grave and FamilySearch in your browser.
- **Hints:** suggested matches for people in your tree, which you accept or reject. Nothing is merged automatically. Built so far: a label on each search result that says how well it fits the person it was searched for. The inbox of hints is not built yet.
- **AI assistant (optional, planned):** Claude suggests record matches with written reasons, and you confirm or reject each one. It works through your own Claude app or your own API key, and it is off by default. Its rules, its sessions, its screens and the connection to Claude Desktop and Claude Code are written. The project owner connected Claude Desktop to a session and used it, and Claude Code called every tool against a session, and its proposals reached the inbox. A first measurement on made-up cases put Claude's judgements beside the app's own matching. The app can also call Anthropic itself with your own API key, with a cap in dollars and an estimated cost shown; that route has not yet been tried with a real key.
- **Privacy:** tree and DNA data stay on your PC. Living people are hidden in exports by default. No telemetry. Today the only thing the app asks of the internet is the download of the place list, when you press its button; it sends nothing about you or your tree. The one exception is the optional AI assistant: while it is on, details of the people being researched are sent to Anthropic.

## What it cannot do

- **It cannot match Ancestry's record search.** No free source lets an outside app search a collection that large. For many records, especially US census records before 1940, the app opens a prefilled search on a free website in your browser instead of showing results itself.
- **No DNA testing.** Later versions will analyse raw DNA files you already have, on your own PC.
- **No online sharing.** There is no hosted service. Collaboration happens through existing free sites such as WikiTree.

See [Data Sources](Data-Sources) for exactly which sources are used and how.

## Installing

Download `RulZ-Kinspora-Setup-<version>.exe` from the [latest release](https://github.com/speedyrulz/rulz-kinspora/releases/latest), and from nowhere else, and run it. It installs for your Windows account only and needs no administrator rights.

- **SmartScreen.** The installer is not signed, so Windows may say it protected your PC. Choose **More info**, then **Run anyway**.
- **Updates.** At start the app says when a newer version is out. **Update now** downloads, checks and installs it and reopens the app; **Not now** leaves it; a switch turns the check at start off. **Check now** in the App updates panel checks whenever you like.
- **Uninstalling** from Windows Settings removes the app and leaves your trees, settings and packs.

To build the app yourself, follow [Development](Development).

## Where a tree is stored

A tree is a folder holding the tree file, `tree.db`, a `backups` folder and, once a picture or document has been added, a `media` folder. By default the app makes it in `Documents\RulZ Kinspora`, or in `Documents\RulZ Ancestry` where that folder already exists from before the new name; you can pick another folder when you create the tree. To move a tree, close it, move its folder in File Explorer, and open it again with "Open a tree folder".

Backups are kept on the same disk as the tree. They protect against mistakes and a damaged file, not against losing the disk. **They hold the tree's data, not its pictures and documents.** To keep a tree safe, copy the whole tree folder somewhere else.

## Moving a tree in from another program

GEDCOM is the file format family tree programs use to pass a tree to one another. The app reads versions 5.5.1 and 7.0 and writes both.

- **To bring a tree in,** export it from the other program as a GEDCOM file (`.ged`) or a GEDZip file (`.gdz`), then use "Bring in a tree from another program" on the start screen. The app makes a new tree from the file and does not change the file.
- **Nothing in the file is dropped.** Details the app has no screens for yet, such as a second note on one thing, are kept exactly as written and go back into an export.
- **After the import** the app says how many people, families, events, sources, and pictures and documents it read, and lists by line number anything in the file it had to repair.
- **To write a tree out,** use Export on the tree screen. People who may be living are left out unless you choose to include everyone.
- **A GEDCOM file names pictures and documents; it does not hold them.** After an import the app shows each one where the file attaches it, marked "Not in the tree", until you give it the file. See [Pictures and documents in GEDCOM files](#pictures-and-documents-in-gedcom-files).
- **A GEDZip file holds the files too.** It is a zip file with a GEDCOM file and the files it names. The import takes its pictures into the tree, and the export can write one.

The import has been tested on files written the way Ancestry writes its exports, including one with 10,000 people. One real export from Ancestry (162 people) has been tried, and came back out line for line. No export from another program has been tried.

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

## Pictures and documents in GEDCOM files

- **What an import shows.** Every picture and document the file names appears on the person's page, under its citation and in "Media", with the title and note the file gave it. Until the tree has the file itself, its tile says "Not in the tree" and the viewer shows the path or web address from the imported file.
- **"Find the files in a folder"** under "Media" looks in a folder you pick, and in the folders inside it, for the missing files by name. It takes a copy of each one it finds and says how many it found. One Undo takes them all out again. A tree exported from Ancestry gives no file names, so this finds nothing for it; use "Choose the file" for each picture.
- **"Choose the file"** in the viewer does the same for one file.
- **The app opens no path a GEDCOM file gives.** It only shows the path. A file comes into the tree from a GEDZip file you imported, or from a file or folder you pick in the Windows dialog.
- **Nothing is downloaded.** A picture named by a web address, as Ancestry's exports do, is shown as a link that opens in your browser. Save the picture yourself, then find or choose it.
- **"Media" can list only the files that are not in the tree,** so you can see what is still missing.
- **Export.** The export dialog asks whether to write the GEDCOM file alone, which names the files, or a GEDZip file, which carries every file the tree holds. Files added in the app are written to both.
- **Living people.** A picture that belongs only to people an export leaves out is left out too, and the export says how many.

Limits:

- **Files are found by name only.** A picture renamed since the GEDCOM file was written is not found. When two files of one name fit equally well, neither is taken; choose the file by hand.
- **Zip files over 4 GB, or with more than 65,534 files, are not read or written.** A larger tree can still be copied as a folder.
- **One file can be two entries** when an imported file lists the same picture in two records. A file added in the app is always one entry.
- **One real export has been tried,** from Ancestry. It names no file for any picture, and its descriptions of pictures are kept but not shown. How other programs write pictures into a GEDCOM file was taken from the two standards. No GEDZip file made by another program has been read either. A file that names its pictures in an unexpected way loses nothing, but shows no picture.

## Places

- **The place of an event is the text you type.** The app never changes it.
- **Places are offered while you type:** first the places your tree already has, then places from all over the world, once the place list is downloaded.
- **The place list is downloaded when you ask,** with "Download the place list" under "Places" on the tree screen. It is about 100 MB, from [GeoNames](https://www.geonames.org/), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It becomes a file of about 76 MB in the app's own folder and can be removed again.
- **What is in it:** 550,000 places. Every town, village, township and county of the United States, the Netherlands, the United Kingdom, Ireland, Australia and New Zealand, and the towns of 500 people and more elsewhere.
- **Finding a place:** type the start of its name. A county, a state or a country after a comma narrows it down: "Springfield, Illinois".
- **Linking a place** says where it lies. "Places" lists every place of the tree, offers the entry of the list that fits each best, and links it with one press. Every event at that place then shares the link. A place picked from the list while typing is linked at once.
- **A tree keeps the coordinates of its linked places,** so it does not need the place list on another PC.

Links are not written to a GEDCOM file. Places are linked one at a time. Churches, cemeteries and streets are not in the list.

## Timeline and map

- **"Timeline and map" on a person's page** tells the life in order: the person's own events, their marriages, and the births and deaths close to them, with how old the person was at each.
- **The age is as sure as the dates.** A date that names only a year gives "age 22 or 23". Events without a date are listed apart.
- **The map marks every place that is linked to the place list,** with the number that stands beside it in the timeline. Places that lie far apart can be looked at one area at a time.
- **The map is drawn from outlines that come with the app:** countries, and the states, provinces and counties of seven countries, from [Natural Earth](https://www.naturalearthdata.com/) (public domain). It asks nothing of the internet.

The map shows borders and coasts, no roads or towns, and the borders are today's. A place that is not linked has no mark; "Places" links it.

## Pages

| Page | Contents |
| --- | --- |
| [Roadmap](Roadmap) | The phases, what each delivers, current status, and what is waiting on outside parties |
| [Architecture](Architecture) | How the app is put together, its security settings and where data is stored |
| [Data Sources](Data-Sources) | Every source, how it is accessed, and its limits |
| [Development](Development) | Building, testing and contributing |
| [Changelog](Changelog) | What changed with each push |

The full project plan is in [docs/PLAN.md](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

## License

MIT. See [LICENSE](https://github.com/speedyrulz/rulz-kinspora/blob/main/LICENSE).
