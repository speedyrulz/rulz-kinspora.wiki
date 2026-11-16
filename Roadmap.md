# Roadmap

The work is split into phases. Each phase has a test that decides when it is done. The full plan, with the reasoning behind each choice, is in [docs/PLAN.md](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

| Phase | Scope | Done when | Status |
| --- | --- | --- | --- |
| 0. Foundations | Repository, monorepo, CI, packaging, data-source manifests, access checklist | An installer builds and the packaged app opens a window | **Done** 2026-11-11 |
| 1. Core tree | Database schema, person and family editing, charts, own-tree search, GEDCOM 5.5.1 and 7.0 import and export, undo, backups | A 10,000-person GEDCOM exported from Ancestry imports in under 10 seconds and round-trips with no differences | **Built; one check open.** Parts 1a to 1d done 2026-11-11. The test is met on a file written in Ancestry's style. A real export from Ancestry of 162 people was tried on 2026-11-13 and round-trips with no differences; a large real export has not been tried |
| 2. Sources, media, places | Citations, media store and deep-zoom viewer, place gazetteer, map, timeline | A scanned record can be attached, cited and viewed at full zoom | **Done.** Parts 2a, 2b and 2c on 2026-11-12, parts 2d and 2e on 2026-11-13. The test is met for a scan added in the app |
| 3. Federated search | Shared HTTP client with rate limiting and caching; WikiTree, Wikidata, Library of Congress, Open Archives, US National Archives, Internet Archive; link-only sources and the clip form | A search returns results grouped by source, and one click attaches a record as a citation | **Done** 2026-11-13 |
| 4. Hints | Matching engine, background job scheduler, hints inbox, side-by-side compare | Hints appear for an imported tree, and precision is measured on a labelled test set | **Done** 2026-11-14, in parts 4.1 to 4.4. Results are found by a search the user starts, for one person or for a person and their direct ancestors, and not by jobs in the background; how well the labels do was measured in part 4.1 |
| 4b. AI assistant (optional) | Tools that let Claude read the tree, search the sources and propose matches; a connector for the user's own Claude app; AI hints with reasons quoted from the record; consent, masking of living people and an activity log; then support for the user's own API key | From Claude Desktop, asking for records for one person puts proposals in the hints inbox, each with reasons quoted from the record, and precision is measured on the Phase 4 test set | All six parts built; parts 4b.5 and 4b.6 not yet tried by the project owner |
| 5. Data packs and more sources | Pack manager, 1950 US census areas, Open Archives dumps; Geni, regional newspapers | Packs install, search offline and uninstall cleanly | **Done.** Parts 5.0 to 5.4 on 2026-11-15 |
| 6. Release | Reports, accessibility, app icon, updates, user documentation. GitHub only: no Microsoft Store build for now (decided 2026-11-15) | The installer from GitHub Releases installs, updates and uninstalls, keeping trees, settings and packs | Planned in six parts on 2026-11-15. Parts 6.0 and 6.1 done 2026-11-15; parts 6.2 (charts and the Ahnentafel), 6.3 (accessibility) and 6.4 (a new-version notice) done 2026-11-16; 6.5 (help, a privacy statement, one-click update and the first release, [0.9.0](https://github.com/speedyrulz/rulz-kinspora/releases/tag/v0.9.0)) done 2026-11-16 |
| 7. DNA and extras | Local analysis of raw DNA files; transcription of record images, locally or through the AI assistant | Open-ended | Later |

## Phase 4 in parts

The parts are numbered 4.1 to 4.4, because "4b" is the AI assistant.

| Part | Scope | Status |
| --- | --- | --- |
| 4.1 | A score for how well a search result fits the person of the tree, shown in the search window and measured on a labelled set of made-up cases | **Done** 2026-11-14 |
| 4.2 | A view that sets a result beside the person, and takes facts of the result over into the tree, each with its citation | **Done** 2026-11-14 |
| 4.3 | An inbox: results kept to look at later, and results turned down that do not come back | **Done** 2026-11-14 |
| 4.4 | A search for several people in one go, started by the user: direct ancestors first, within every source's limits, with a count of what will be asked | **Done** 2026-11-14 |

Part 4.4 needed a decision of the project owner. The plan has jobs in the background that ask the sources for each person; the rule of Phase 3 is that the app asks nothing of the internet unless the user presses a button for it. The rule was kept: one press starts a search that is bounded, can be seen and stopped, names the services and how many requests it will send, and never starts by itself. The project owner decided on 2026-11-14 that one press may cover a person and their direct ancestors, and that such a search asks WikiTree and Open Archives only. Part 4.3 had a decision of its own, since results were kept in memory only and some sources' terms bar keeping what they return: the project owner decided on 2026-11-14 that results may be stored on disk.

### What part 4.1 delivered

- **A label on each result that is a person or a record of one:** "Fits well", "May fit", "Little to go by", "Some details conflict" or "Does not fit", with what agrees and what speaks against it.
- **Worked out on the user's PC** from the tree and from what the source already sent. Nothing is stored and nothing is sent.
- **A measurement on labelled cases of made-up people,** which fails when a later change makes the labels worse.
- 1101 unit tests and 39 end-to-end tests.

Limits of part 4.1: the measurement says nothing of how often a label is right for real records; relatives are not compared; places are compared by the town's name only; the app does not know how common a name is; there is no filter that hides what does not fit. Since later on 2026-11-14 the results of one answer of a service stand by their label, those that fit well first; they are not ordered across the pages of "More results".

### What part 4.2 delivered

- **"Compare" on a result that is a person or a record of one:** the dates and places of the person's birth, baptism, death and burial, as the tree has them and as the record says, and how the two stand.
- **Ticks, and one press.** The user ticks what to take over; nothing is ticked at the start. One press writes it and cites the record for the person and for each event, as one step that one Undo takes back.
- **What says less is not offered,** and a baptism is not written as a birth, nor a burial as a death. Nothing is taken from a record that only names the person.
- **The app's page sends choices, never values,** and a press is refused when the tree is no longer as the window showed it.
- 1185 unit tests and 40 end-to-end tests.

Limits of part 4.2: places are compared by their words, so two ways of writing one place are not known to be the same; a cremation is not set beside a burial; a second event of a type cannot be added; names, the sex and marriages are not taken over.

### What part 4.3 delivered

- **"Keep for later" and "Not this person" on every result of a search.** Both are saved in the tree's file for the person the result was found for, each as one step that one Undo takes back.
- **An inbox,** opened from the bar at the top: what is kept, with the day it was read and how well it fits the person now, and what was turned down. A kept result can be compared, attached as a source, turned down or removed.
- **A later search leaves out what was turned down** for that person, says how many, and can show them and allow them again.
- **What is read back from a tree's file is checked again,** and of a source whose terms bar keeping what it returns only the record's identifier is used.
- 1217 unit tests and 41 end-to-end tests.

Limits of part 4.3: a kept result is not read again from its source; only the user puts a result into the inbox; turning down is for one person and one result at a time; the inbox is not sorted by fit; a tree holds 5,000 kept or turned-down results at most.

### What part 4.4 delivered

- **"Search for ancestors" on a person's page:** a list of who would be asked for and what would be sent for each, who is left out and why, how far back (up to five generations) and which services (WikiTree, Open Archives), and how many requests the press sends at most.
- **One request for each person at each ticked service,** at least a second apart, nothing asked twice, and a service left alone that says it is asked too often or fails twice in a row.
- **Each person is looked at again just before their request is sent,** and nothing is sent for one who changed or may now be living.
- **The search ends with "Stop", its window, its tree and the page,** and never starts by itself.
- **The results person by person,** with the labels and buttons of a search for one person. Nothing is written into the tree but by a press for one result.
- 1230 unit tests and 44 end-to-end tests.

Limits of part 4.4: it was tried against WikiTree once (three people, three requests, each answered) and not against Open Archives; direct ancestors only, and no way to untick one person; the first 20 results of each service; the app does not remember who was asked for; results are kept or attached one at a time; no source of texts and not Wikidata.

## Phase 3 in parts

| Part | Scope | Status |
| --- | --- | --- |
| 3a | The HTTP client, the search for a person at WikiTree, the search window, and a weekly check against WikiTree itself | **Done** 2026-11-13 |
| 3b | Attaching a result as a citation (a web address and the day consulted on a citation), the clip form, and links to sites the app never fetches | **Done** 2026-11-13 |
| 3c | Library of Congress and Internet Archive: search by text, results that are not people | **Done** 2026-11-13 |
| 3d | Open Archives and Wikidata | **Done** 2026-11-13 |
| 3e | The US National Archives catalog: the user's own key and its monthly quota | **Done** 2026-11-13 |

The phase's test is met for one source by parts 3a and 3b. Sources that need a key come last.

### What parts 3a and 3b delivered

- **"Search records" on a person's page,** behind a notice that says what is sent. Four fields go to WikiTree when "Search" is pressed, and at no other time. No search is made for a person who may be living.
- **One HTTP client** that keeps every source to its own address and its own limits, without cookies.
- **A web address and the day consulted on a citation,** in the form and in GEDCOM files both ways.
- **"Attach as a source"** on a result: one click, one undo step, one source per site.
- **A search at Find a Grave or FamilySearch opened in the browser,** and a form that cites a page by its pasted address. The app fetches neither.
- 960 unit tests and 37 end-to-end tests.

### What part 3c delivered

- **A form for words,** "Newspapers and books", beside the form for a person.
- **The Library of Congress** searched in the text of its newspaper pages, by words, years of printing and state.
- **The Internet Archive** searched in the titles, authors and descriptions of its books, by words.
- **Texts as results:** a page of a newspaper or a book attaches as a source with one click.
- **Pauses that outlast the app,** and a pause when a service answers with a web page that asks whether one is a robot.
- **A numbered notice** that says what each service is sent.
- 1005 unit tests and 38 end-to-end tests.

### What part 3d delivered

- **Open Archives:** records of Dutch and Belgian archives that name the person in some role, searched by name and a span of years.
- **Wikidata:** entries of people of some note, searched by name.
- **A record of an event** as a kind of result of its own, beside a person and a text.
- **Nobody who may be living is shown,** by the tree's own span of 110 years.
- 1036 unit tests and 38 end-to-end tests.

### What part 3e delivered

- **The catalog of the US National Archives,** searched for words.
- **A key of the user's own,** typed in once and kept encrypted by Windows for the user's account.
- **A count of the month** that stops below the Archives' limit.
- **Nothing the Archives send is stored,** as their terms ask.
- 1070 unit tests and 39 end-to-end tests.

Limits of part 3e: the years of a description did not show when the project owner tried the search with their own key (the search itself works); a description is cited by its identifier and address, without its title; scans are not shown.

Limits of part 3d: one record is not read in full (the other people it names, its scan); Wikidata's family links and places are not read; no search by place or kind of record.

Limits of part 3c: no search inside the text of books; a result does not say where on a newspaper page the words stand; the state is the only place a search can be kept to.

Limits of parts 3a and 3b: WikiTree is the only source searched for people; a result is cited for the person as a whole and its facts are not taken over into the tree; the search addresses of the two link-only sites were not tried against the sites; two sources cannot be merged. The full list is under "Phase 3a outcome" and "Phase 3b outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

## Phase 2 in parts

| Part | Scope | Status |
| --- | --- | --- |
| 2a | Sources and citations: the screens to add, cite, edit and remove them, GEDCOM both ways, and the upgrade of trees imported earlier | **Done** 2026-11-12 |
| 2b | Pictures and documents: a store inside the tree folder, attaching a file to a person, a family, an event, a citation or a source, and a viewer with zoom | **Done** 2026-11-12 |
| 2c | Pictures and documents in GEDCOM files: reading media records and the lines that point at them, writing both, the upgrade of trees imported earlier, GEDZip files | **Done** 2026-11-12 |
| 2d | Notes and places: notes as fields, a place table, the gazetteer and place suggestions while typing | **Done** 2026-11-13 |
| 2e | A map of a person's events, and the life timeline | **Done** 2026-11-13 |

The phase's test, "a scanned record can be attached, cited and viewed at full zoom", is met by parts 2a and 2b for a scan added in the app. The decision part 2e waited for, where map tiles come from, was made on 2026-11-13: there are none; see [Decisions](#decisions).

Part 2b was first planned to include GEDCOM media records and GEDZip files. They became part 2c, so the phase has five parts instead of four. The store, the screens and the viewer are useful on their own. Reading media records needed the same three things together as sources did: an import, an upgrade for trees imported earlier, and a test that the two agree.

### What part 2d delivered: notes

- **A note on a person, an event and a source,** each with a form. A person's note has its own section on the person's page; an event's note shows under its details.
- **GEDCOM.** The first `NOTE` line with its own text under a person, an event or a source is that note, read and written. An untouched import still exports line for line.
- **The tree file format is at version 7.** Trees imported earlier get their notes from the lines they kept. An earlier build cannot open a tree once this build has opened it. A copy is put in the backups folder first.
- **A merge keeps both notes:** one as the note, and the other joined to it or kept as written.

Limits: one note per thing; a family and a name have no note field; notes are not in the search. The full list is under "Phase 2d outcome: notes" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

### What part 2e delivered

- **A timeline on a person's page:** their own events, the events of their couples, and the births and deaths close to them that can lie within their life, each with the person's age as far as the dates allow. Events without a date are listed apart.
- **A map** with a numbered mark for every linked place, groups for places more than 700 km apart, buttons to enlarge it, and a list of the marks.
- **Outlines that ship with the app,** from [Natural Earth](https://www.naturalearthdata.com/) (public domain): every country, and the states, provinces and counties of seven countries. One file of 618 KB. The map asks nothing of the internet.
- 856 unit tests and 34 end-to-end tests.

Limits: borders and coasts only, and today's borders; the map cannot be dragged; there is no map of a whole tree. The full list is under "Phase 2e outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

### What part 2d delivered: places

- **Places offered while typing,** in the event form and the forms that add a person: first the places the tree already has, then places from the place list.
- **The place list,** downloaded from GeoNames when the user asks: about 100 MB, built into a file of 76 MB with 550,187 places. It is the only request the app makes of the internet.
- **Links.** A place of a tree can be linked to an entry of the list, which gives it coordinates. The link belongs to the text of the place, so every event there shares it. The text itself never changes, and GEDCOM files are as before.
- **The "Places" window** lists the places of a tree, offers the entry that fits each best, links and unlinks, and holds the download.
- **The tree file format is at version 8.** An earlier build cannot open a tree once this build has opened it. A copy is put in the backups folder first.
- 830 unit tests and 34 end-to-end tests.

Limits: links are not written to GEDCOM files; places are linked one at a time; only six countries are in the list down to their villages. The full list is under "Phase 2d outcome: places" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

### What part 2c delivered

- **The pictures and documents an imported file names.** A GEDCOM file names a picture as a media record that other lines point at, or as a description written in place under a person, a family, an event, a citation or a source. Both become a file of the tree with its title and note, attached to what the file attaches it to. It shows on the person's page, under its citation and in "Media", like a file added in the app.
- **"Not in the tree".** A GEDCOM file names files and does not hold them. Until the tree has the file itself, its tile says "Not in the tree" and the viewer shows the path or web address the imported file gave. A web address is a link that opens in the browser.
- **Giving the tree the files.** "Find the files in a folder" under "Media" looks in a folder the user picks, and in the folders inside it, and takes a copy of each file it finds, as one undo step. "Choose the file" in the viewer does the same for one file. A filter lists only the files that are not in the tree.
- **GEDZip, both ways.** The import reads a `.gdz` file, or any zip file that holds one GEDCOM file, and takes the pictures in it into the tree. The export dialog offers a GEDZip file, which packs the GEDCOM file with every file the tree holds.
- **Export.** A GEDCOM file names the files of the tree: the imported ones as they were written, line for line when nothing was edited, and the ones added in the app as new records. An edited title or note changes one line, or one line in each place a description stands. A file taken away from something loses its line there. A deleted file loses its record and every line that pointed at it. In GEDCOM 7.0, which has no description in place, each becomes a record.
- **Trees imported before this part are upgraded** when they are opened. Their media records and media lines, which were kept as written, become files and attachments exactly as a fresh import of the same file would make them. Files attached in the app before the upgrade stay first in each list.
- **Living people.** A picture attached only to people and things an export leaves out is left out too, and the export says how many.
- A checked contract of 62 functions between the page and the main process.
- 680 unit tests and 32 end-to-end tests.

Measured on a solid-state disk, with the files just written, so partly from memory: a GEDZip file with 100 files of 5 MB each (500 MB) is written in 0.7 seconds and imported in 1.1 seconds. Those 100 files are found in a folder and taken in 1.1 seconds. Upgrading the 10,000-person sample tree, which has 1,000 lines that point at one portrait, takes 0.4 seconds. The import and the export of that sample take as long as before this part.

Decisions made in part 2c:

- **The app opens no path a GEDCOM file names.** Such a path can be anything on the computer, and a file from someone else must not be able to pull a document into a tree that is later shared. Files come only from the archive the GEDCOM file came in, by a path that stays inside it, or from a file or folder the user picks in the system dialog.
- **Nothing is downloaded.** A picture named by a web address has to be saved by the user and then found or chosen.
- **The zip code is the app's own,** on the compression that comes with Node.js, with no library added. It never writes a file under a name from an archive, and unpacks no entry beyond the limit it is given: 500 MB for a picture or document, 256 MB for the GEDCOM file.
- **Two records of an imported file that name one picture stay two entries,** so that the file can be written back as it was.
- **Files are matched by name.** When two files of one name fit equally well, neither is taken.

Changed from earlier parts:

- **The tree file format is at version 6.** An earlier build cannot open a tree once this build has opened it. A copy is put in the backups folder first.
- **"One file is one entry" now holds only for files added in the app.**
- **An import report counts pictures and documents,** and no longer counts media records among what is kept as written. A person's page no longer lists media lines among the items the app has no fields for.
- **An export writes the files added in the app,** which part 2b left out and said so.
- **GEDZip files are no longer refused.**

Not done in part 2c:

- **One real export has been tried since (2026-11-13), from Ancestry;** see the Changelog for what it showed. Before that none had been, and here it matters most. How Ancestry, Family Tree Maker, RootsMagic, Gramps and the others write media was taken from the two standards and from memory of such files. The sample in Ancestry's style has one media record. A file that names its pictures in a way not thought of keeps those lines as written, which loses nothing, but shows no picture.
- **No GEDZip file made by another program was read.** The archives in the tests were written by this app, and one by Windows' own zip tool.
- **Archives over 4 GB are neither read nor written** (the ZIP64 format), nor are more than 65,534 files in one archive. The export stops when it reaches the limit, says so, and leaves no half-written file behind. A larger tree can still be copied as a folder.
- **A file is found by its name only.** A picture that was renamed since the GEDCOM file was written is not found. There is no way yet to pick between two files of one name, other than choosing the file for each entry by hand.
- **The folder search looks at 50,000 files and 12 folders deep at most,** and blocks the window while it copies, as adding files does.
- **Only the first file of a media record that names several is the file.** The other file lines are kept and exported, and shown nowhere.
- **What a media line carries beyond the pointer is not shown:** a cropping, a title for that one use, a program's own "main picture" mark. It is kept and exported.
- **A description in place that differs in one line is another entry.** Two people with the same photograph, one of them marked as the main picture, get two entries that name one file.
- **Media under a note, an association, a submitter or a name is not attached to anything.** The line is kept as written.
- **A file's kind is guessed until the tree holds it,** from the format the GEDCOM file states or the ending of the name. A wrong guess corrects itself when the file is taken in.
- **An export to 7.0 writes file names as they are.** GEDCOM 7.0 wants a path with special characters written in a coded form, and only the names this app makes are sure to need none.
- **Nothing limits the total size an archive can make an import copy.** One entry is limited to 500 MB, but an archive that names very many large files can still fill the disk.
- **The Backups dialog counts every picture and document as a file in the media folder,** also those the tree only knows of.
- **The web address link was not clicked in a test.** The tests check the link; it opens through the same code as the app's other links.
- **The upgrade from version 5 was tested on trees built by the tests,** not on a file saved by the earlier build.
- **The new screens were checked by eye in light colours only,** in one small window.

### What part 2b delivered

- **A media folder in every tree.** A picture or document that is added is copied into the `media` folder of the tree, under a name worked out from its contents. The file that was chosen stays where it was. The same file added again is not copied again; it is attached once more.
- **Files on a person's page.** A "Pictures and documents" section shows everything attached on the page as small pictures: the files of the person, of their events, of their families, and the scans of the citations on the page, each with a line saying what it belongs to. "Add pictures or documents" takes one or many files from the system dialog.
- **Files of an event, a family, a citation and a source.** "Files" beside every event and for a family lists and adds them. A citation shows its scans where it is listed for a fact and in its own form. A source has files of its own on its page.
- **A viewer with zoom.** A picture opens fitted to the window. It zooms with the buttons, the mouse wheel (at the pointer), the keyboard and a double-click, up to its real size and on to eight times that, and is moved by dragging. The viewer also holds the file's title and description, what it is attached to (with a "Remove" for each), and the buttons to open it in another program, show it in its folder, and delete it from the tree.
- **The list of every file.** "Media" on the tree screen lists the files of the whole tree, the one added last first. It finds them by title, description or file name, and can show only those attached to nothing. Files can be added there without attaching them.
- **Documents.** Any kind of file can be added, up to 500 MB each and 100 at a time. The app draws JPEG, PNG, GIF, WebP, BMP and AVIF itself. Other files, PDF and TIFF included, get a small preview where Windows can make one, and are opened in the program Windows uses for them. A file whose kind could run is kept and shown in its folder, and never opened.
- **Undo, merging and deleting.** Adding, attaching, removing and deleting files and editing their details are undo steps. Several files added in one go are one step. A merge moves the files of the record that goes away to the record kept, and an event with a file attached is never dropped as a repeat. Deleting a person, event, citation or source leaves its files in the tree, attached to nothing.
- **A file that has gone** from the media folder is shown as missing. Adding the same file again puts it back with its title and attachments.
- A checked contract of 60 functions between the page and the main process.
- 599 unit tests and 31 end-to-end tests.

Measured on a solid-state disk, with the files just written, so partly from memory: 40 files of 5 MB each are taken into a tree in 0.33 seconds, and one 200 MB file in 0.22 seconds. A person's page with 41 files is read in 0.3 ms. Windows returned a 240 by 320 preview of a 2,400 by 3,200 scan.

Decisions made in part 2b:

- **A file in the media folder is never changed or removed by an edit.** Deleting a file from the tree removes its entry and leaves the copy. Undo, redo and a restored backup therefore always find the file. The price is that disk space is not freed.
- **A file attached to nothing stays in the tree.** A citation that supports nothing is removed, because a GEDCOM file has no place for it. A picture is worth keeping on its own.
- **One file is one entry, however often it is added.** Its title and description are edited once.
- **The page never names a file by its path.** Files are picked in the system dialog, and from then on a file is known by its id.
- **Opening a file never runs it.** Only kinds on a fixed list (pictures, documents, sound, film) are handed to another program.

Changed from earlier parts:

- **The tree file format is at version 5.** An earlier build cannot open a tree once this build has opened it. A copy is put in the backups folder first, as since part 2a.
- **A tree folder holds a `media` folder** beside `tree.db` and `backups`.
- **The page may load pictures from one new place,** the app's own `rulz-media:` address, which the main process answers only from the open tree's media folder.
- **An export says how many files it left out.** A GEDCOM file written by this build does not mention files added in the app.
- **The Backups dialog says that backups do not hold pictures and documents,** once a tree has any.

Not done in part 2b:

- **GEDCOM files know nothing of the files added in the app,** and the media records of an imported file are still lines kept as written, shown nowhere in the app. Part 2c did both, with GEDZip.
- **Disk space is never freed.** A file deleted from the tree stays in the media folder, so that Undo can bring it back, and the undo history has no end yet. A clean-up needs the pruning rule for the change log first.
- **Backups do not include the media folder.** They protect the tree's data, not its pictures. Copy the whole tree folder.
- **A file already in the tree can be attached to something else only by choosing the same file again** in the system dialog. There is no "choose from this tree" yet.
- **Files cannot be dragged into the window or pasted.**
- **No picture stands for a person.** Lists and charts show no portraits, and the order of the files on a page cannot be changed.
- **No regions.** A face in a group photograph or one entry on a page cannot be marked.
- **No text is read out of a picture,** and a file has no date or place of its own.
- **PDF, TIFF, HEIC, sound and film are not shown in the app.** They open in another program.
- **Very large pictures are drawn whole.** There are no tiles, so a scan of several hundred megapixels may be slow or fail to draw. The largest picture tried was 2,400 by 3,200.
- **The small pictures depend on Windows.** They were checked on one PC only. On a PC where Windows returns none, lists fall back to the full files and get slow. The end-to-end tests accept either.
- **Copying a file blocks the window,** like an import. A slow or network disk was not tried.
- **The upgrade from version 4 was tested on a tree built by the tests,** not on a file saved by the earlier build.
- **The new screens were checked by eye in light colours only,** in one small window.
- **Real photographs and scans were not tried.** The test pictures are generated patterns, and no JPEG from a camera or scanner went through the viewer.
- **Still no real export from Ancestry or any other program has been tried.**

### What part 2a delivered

- **Sources.** A "Sources" button on the tree screen lists every source with how often it is cited, and finds one by title or author. A source has a title, an author, where it was published or is kept, a short title and its own text. It can be added before anything cites it, edited in place and deleted.
- **Citations.** "Sources" beside every name and event on a person's page, and for a family and for a person as a whole, lists what that fact rests on. A citation says where in the source (a page, a sheet, an entry), what it says there, how far it can be trusted, and a note. It is added with a source already in the tree or with a new source made in the same step.
- **One citation for several facts.** Where a source is already cited on the person's page, the form offers to use that citation again. The person's page lists each citation once with everything it supports, for example "Name, Birth, Residence", and an edit changes it for all of them.
- **A source's page** lists its citations with the facts they support and the people concerned. A click on a name opens that person. It also shows the lines of an imported source the app has no fields for.
- **GEDCOM.** Source records and the lines that cite them are read in and written back. An untouched import still exports line for line. An edited citation changes one line in each place it stands. A citation used for another fact is written there with the lines its first copy had. A new source gets the first free number of the form `S1`.
- **Trees imported before this part are upgraded** when they are opened. Their sources, which were lines kept as written, become sources and citations exactly as a fresh import of the same file would make them.
- **Merging and deleting.** A merge moves the citations of the record that goes away to the record kept. A name or event with a citation is never dropped as a repeat. Deleting a person, family, event or name removes its citations, and Undo brings them back.
- A checked contract of 51 functions between the page and the main process.
- 552 unit tests and 28 end-to-end tests.

Measured on the 10,000-person sample tree, which has 20 sources and 10,000 citations that support 20,000 facts: a person's page with its citations is read in 0.3 ms, the list of sources in 0.5 ms, and a page of 50 citations of one source with the facts they support in 2 ms. Upgrading the tree from the earlier format takes about 1.1 seconds.

Decisions made in part 2a:

- **A citation exists only while it supports something.** When the last fact it supports is deleted or stops citing it, the citation is deleted in the same undo step. A GEDCOM file has no place for a citation that supports nothing, so it would otherwise be lost in an export without notice.
- **Lines of a file that say the same are one citation.** Ancestry writes a citation out again under every fact it supports. Lines that cite the same source in exactly the same words are shown once.
- **Deleting a source deletes its citations.** The app says how many there are first.

Changed from earlier parts:

- **The tree file format is at version 4.** As before, an earlier build cannot open a tree once this build has opened it. New in this part: the tree is copied to its backups folder before it is upgraded.
- **An import report counts sources and citations,** and no longer counts source records among what is kept as written.
- **A person's page lists citations as sources,** not as GEDCOM text. Lines under a name or an event that cite a source are now visible; before, they were shown nowhere.
- **The import is slower.** Writing the 10,000-person sample to the database takes about 3.2 seconds, against 2.4 seconds without its sources. In the app the whole import took 3.2 to 3.6 seconds in three runs. The limit of the Phase 1 test is 10 seconds.

Not done in part 2a:

- **No repositories.** Where a source is kept (an archive, a library, a website) is a record of its own in GEDCOM. That record is kept as written and exported, and shown nowhere. A source added in the app has the "published or kept" field for it.
- **No web address or date consulted on a citation.** Both arrived with part 3b.
- **A citation cannot be moved to another source, and two sources cannot be merged.** A file that names one census under two source records keeps two sources.
- **A citation is used again only from the same person's page.** The same household entry for a brother has to be typed again, and is then a second citation.
- **Some source lines of a file are not citations:** a source described in place with no record of its own, a line that points at no record of the file, the second of two equal citations of one fact, and citations under notes and similar structures. They stay kept as written. Those directly under a person show as GEDCOM text; the others are not shown.
- **What a citation carries beyond its four fields is not shown:** Ancestry's record number, a link to a picture, a second quotation. It is kept and exported.
- **Only the first title, author and so on of a source record is a field.** A second line of the same kind is kept as written.
- **Two citations that differ only in a line the app does not show** look alike on screen.
- **How far a citation can be trusted is one value for the citation,** using GEDCOM's four steps. A census can be good evidence for a residence and poor evidence for a year of birth, and the app cannot say so.
- **Sources are found by a plain text match** on title, author and short title. The list shows the first 200. A source's page shows up to 200 of its citations, 50 at a time.
- **An upgrade cannot be undone inside the app.** The copy made before it is in the tree's backups folder and opens in the earlier build.
- **The upgrade was tested on trees of the earlier format built by the tests,** not on a tree file saved by the earlier build itself. The format of such a tree is made by the same three migrations, so the two should not differ, but no file from the earlier build was kept to prove it.
- **The new screens were checked by eye in light colours only,** at one window size.
- **Still no real export from Ancestry or any other program has been tried.** Programs differ most in how they write sources, so this matters more than it did.

## Phase 1 in parts

| Part | Scope | Status |
| --- | --- | --- |
| 1a | Tree database layer: migrations, schema, people, names, families, events, dates, undo and redo, own-tree search | **Done** 2026-11-11 |
| 1b | Tree screens: create and open a tree folder, person list and page, editing, undo and redo, search box, backups | **Done** 2026-11-11 |
| 1c | GEDCOM 5.5.1 and 7.0 import and export | **Done** 2026-11-11 |
| 1d | Charts, relationship calculator, duplicate detection and merge | **Done** 2026-11-11 |

### What part 1d delivered

- **Four charts,** opened with "Chart" on a person's page: ancestors (a pedigree), descendants, an hourglass of both, and a fan of ancestors. Each has a choice of 2 to 8 generations (7 for the fan), zoom, "Fit", and dragging to move. Clicking a person puts them at the centre. Clicking the person at the centre opens their details. A box shows "more…" where the tree goes on beyond the chart.
- **How the charts treat awkward families.** A person with two sets of parents is drawn with their birth parents. An unknown parent leaves an empty place, so the father's side stays above and the mother's below. Each partner is drawn under the person, and the children of each partnership hang from that partner on a line of their own. An ancestor who appears on two lines is drawn twice.
- **A relationship calculator,** opened with "Relationship" on a person's page. It names blood relationships of any distance, such as "second cousin once removed", "3rd great-grandmother" and "half-sister". It lists the people in between and the ancestors shared, and says when two people are related in more than one way. It also names partners, and relatives through one partnership, such as "father-in-law", "stepson" and "wife of an uncle".
- **Duplicate detection,** opened with "Duplicates" on the tree screen. It compares everyone in the tree and lists the pairs most likely to be one person, each with a score from 50 to 100 and the reasons: names (including spelling variants, initials and every name a person has), years of birth and death, places, and parents and partners who are the same or have the same names.
- **Merge,** from that list or with "Merge" on a person's page. The two records are shown side by side and the user chooses which to keep. A pair can instead be marked as different people, and is then not offered again.
- **Rules for a merge.** Nothing is merged automatically. A merge moves names, events and family links to the record kept and drops only exact repeats. It is one undo step. A person cannot be merged with their own ancestor, descendant or partner.
- **Merges and GEDCOM.** After a merge, an export writes one record that carries the kept lines of both, and every line that pointed at the merged record points at the one that is left. Undoing the merge gives the original file back.
- A checked contract of 41 functions between the page and the main process.
- 488 unit tests and 25 end-to-end tests.

Measured on the 10,000-person sample tree: the people for a chart are read in about 1 ms for an ordinary family, a relationship is found in under 1 ms, and a merge takes 6 ms. The duplicate scan takes about 2 seconds and stops at its limit of four million comparisons.

Changed from earlier parts:

- The tree file format is at version 3. A tree made by an earlier build is upgraded when it is opened, and an earlier build can then no longer open it.
- An export no longer leaves a line pointing at a person who was deleted since the import. Part 1c dropped the deleted person's record but left lines elsewhere that pointed at it.

Not done in part 1d:

- **The duplicate scores are not validated.** The weights were set by hand and tried on made-up people. Nobody has checked on a real tree how many of the listed pairs are true duplicates, or how many true duplicates are missed. Phase 4 plans a labelled test set. Until then the list is a suggestion, and the comparison screen is the safeguard.
- **Some duplicates are not found.** Two records are compared only when their surnames sound alike, start with the same four letters, or differ only in the first letter. A woman entered once under her maiden name and once under her married name is found only if one record lists both names. In a group of more than 300 people with one surname, given names that start with different letters (Catherine, Katherine) are not compared.
- **A file still cannot be imported into an existing tree.** Import, duplicate detection and merge exist, but not the step that joins them.
- **A merge cannot choose between two values.** It keeps both versions of every fact, and the user deletes the wrong one afterwards. Only sex and living status are single values, and the record kept wins where it states them.
- **Families are joined only when both partners are the same.** Two families of one person, each with an unknown partner, are left as two, because the unknown partners may differ.
- **Relationships through more than one partnership are not found,** for example the brother of a sister-in-law. Step-brothers and step-sisters are reported as no relationship.
- **"Husband" and "wife" are used only when a marriage event is recorded.** Otherwise the word is "partner". Adoptive, foster and step links count like birth links when a relationship is worked out, and the answer does not say which kind was followed.
- **A "half" relationship can be reported as full, or the reverse,** in rare trees where two people are related in several ways and the same ancestors are reached by two routes.
- **There is no home person.** The relationship question is asked for one pair at a time.
- **A printed or saved chart is one page.** It is scaled to fit, and a chart too big to read at half size is refused; there is no printing across several pages. Printing on a real printer is not yet proven.
- **Chart limits.** The fan shows at most six generations of ancestors and the other charts at most seven. A descendant chart stops at 1,000 descendants. Long names are cut off, and the full name is in the tooltip.
- **A very large descendant chart is slow to draw.** Every box is an element on the page, and 1,000 descendants with their partners make 2,000 of them.
- **The duplicate scan blocks the window while it runs.**
- **The charts were checked by eye in light colours only,** and at one window size. Dragging was not tried on a touch screen.
- **The unexplained crash of part 1c happened again, once.** In one of about twelve full runs of the unit tests, the 10,000-person GEDCOM test stopped before reporting its results. Eight further full runs in a row passed. The cause is still unknown, so a run of the unit tests, locally or in CI, can fail for this reason and pass when repeated.

### What part 1c delivered

- **Import.** A card on the start screen reads a GEDCOM 5.5.1 or 7.0 file into a new tree. Files in UTF-8, UTF-16, ANSEL, Windows-1252 and the old IBM PC character set are read.
- **What goes into the tree.** People, names, sex, events, families and how each child is linked, including the lines Ancestry adds for events and child links the standard lacks.
- **What is kept as written.** Everything else: sources, notes, media and other programs' own tags. A person's page lists the lines kept for that person.
- **An import report.** A line that breaks the format's rules is read as well as possible and listed by line number.
- **Export.** A button on the tree screen writes GEDCOM 5.5.1 or 7.0. A tree exported in the version it was imported in comes out the same, line for line, apart from the header. After an edit, only the edited lines differ.
- **Living people are left out of an export** unless the user chooses to include everyone.
- A checked contract of 36 functions between the page and the main process.
- 385 unit tests and 22 end-to-end tests.

Measured on a file of 10,000 people and 261,000 lines, written the way Ancestry writes its exports: the import takes about 3 seconds from picking the file to the tree being on screen, and the export takes under 1 second.

Changed from earlier parts:

- The tree file format is at version 2. A tree made by an earlier build is upgraded when it is opened, and an earlier build can then no longer open it.
- Every database connection keeps its temporary data in memory, and record ids are generated faster. Both make ordinary edits faster too.

Not done in part 1c:

- **It has not been tried on a real export** from Ancestry, Family Tree Maker, RootsMagic, MyHeritage or Gramps. The test files were written to look like Ancestry's exports. The official GEDCOM 7.0 test files were not used either.
- A file cannot be merged into a tree that has people in it. An import always makes a new tree. Part 1d added duplicate detection and merge, but not the step that joins them to an import.
- An import cannot be undone, and a tree cannot be deleted in the app. To discard an imported tree, close it and delete its folder.
- GEDZip files (`.gdz`) are refused, with a message to unzip them first. Media files are not copied. Since part 2c a GEDZip file is read and its files are taken into the tree.
- Sources, notes and media have no screens. Lines kept directly under a person are shown on that person's page as GEDCOM text. Lines kept under a name, an event or a family are not shown anywhere yet. Part 2a added the screens for sources, part 2b the screens for pictures and documents added in the app, and part 2c shows the pictures and documents an imported file names. Notes still have none.
- Export to the other version is partial. What the app has screens for is converted. For kept lines a limited set of rewrites is applied, and the rest is written as it is. The export says how many such items there were.
- A description typed on an event such as a birth is written on the event's own line in 5.5.1, as Ancestry does, although the standard allows only `Y` there. In 7.0 it is written as a note under the event.
- Editing a name written surname first rewrites it given name first. Unedited names are untouched.
- A family with more than two partners keeps the third as a line, not as a partner.
- The export is not identical in four cases: a file that was not in UTF-8 comes back as UTF-8; blank lines are dropped; a continuation line that came after other sub-lines moves up; and a repaired link changes the lines of that link.
- The living rule does not reason from relatives, so a tree with few dates leaves out more people than necessary. Notes and sources that are kept as written may mention living people and are exported as they are.
- The window does not respond while an import runs. That is about 3 seconds for 10,000 people. There is no progress bar, and files over 256 MB are refused.
- A tree is upgraded in place when a newer build opens it, with no backup made just before. Since part 2a a copy is put in the tree's backups folder first.
- The Windows open and save dialogs are replaced by stand-ins in the automated tests, so the real ones are not covered by a test.
- During one run of the unit tests, the 10,000-person test stopped with a Windows access violation. It did not happen again in ten further full runs, and no cause was found. It happened once more during part 1d.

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
- The tree is not drawn. Charts arrived with part 1d.
- One parent cannot be removed for one child only. "Remove from this family" takes the person away from both parents.
- A second set of parents can be added only once the first set has two parents.
- Witnesses and events shared by several people have no screen yet.
- Living or deceased is not worked out from events on the person's page. A person with a death date shows "Not stated" until it is set by hand. Since part 1c an export does work it out, to decide who to leave out.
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
- Places are kept as typed text. A place table arrives with the gazetteer in Phase 2. (It arrived in part 2d.)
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

Limits on the AI: its tools can read and propose but cannot edit the tree; every reason it gives must quote the record, and the app checks the quote; searches go through the same connectors and rate limits as everything else; living people are always masked; notes, media and DNA data are never sent. Details are in [section 7 of the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#7-ai-assistant-optional).

### The parts of Phase 4b

Planned on 2026-11-14.

| Part | What it is | Status |
| --- | --- | --- |
| 4b.1 | The rules, with no screen: what the AI's tools read of a tree and of a record, which sources may be passed on, and the check of a quote and of a proposal | Done 2026-11-14 |
| 4b.2 | An AI session the user starts, for chosen people and services, with a count of requests and an end; proposals held in memory; an activity log | Done 2026-11-14 |
| 4b.3 | The screens: the consent notice, the window that starts a session and shows what it does, with Stop, and the AI's proposals in the inbox | Done 2026-11-14 |
| 4b.4 | Route A: the connection between the app and Claude Desktop or Claude Code | Done 2026-11-14 |
| 4b.5 | Measuring the AI on the made-up cases of part 4.1, beside the app's own labels | Done 2026-11-15 |
| 4b.6 | Route C: the user's own API key | Built 2026-11-15; not yet tried with a real key |

Part 4b.1 is a package that nothing calls yet. It holds the readers of a tree for the AI's tools (a person who may be living is never given, and no free text of the user), the form a record is passed on in, the field that says which services may be passed on (WikiTree, Open Archives and Wikidata so far), and the checks of a quote and of a proposal.

Part 4b.2 is the session, which nothing in the app starts yet. An AI may use the tools only within a session the user started, for a person and up to three generations of their ancestors and for the services the user ticked. A session has 10 questions for each service and 500 calls in all, and it ends on Stop, after 15 minutes without a call, when the tree closes or when the assistant is turned off. A question to a service must be under a name the tree has for the person, or another spelling that differs by a letter or two, with years within 10 of the tree's. Proposals stay in memory, and every call is written to an activity log that keeps 90 days.

Part 4b.3 is the screens. A button "AI assistant" on a person's page opens a window that shows the notice until the user agrees, then lists who a session would be for and which services it may ask, and shows a session while it is under way, with every question as it was asked. A session goes on when the window is closed, with a line above the tree, and ends when the page is loaded again. The AI's proposals are a third list of the inbox, each with the reasons whose quotes the app found in the record; a proposed record that is kept takes those reasons along into the tree's file, where they are checked again whenever they are read back. The activity log can be read and cleared on screen.

Part 4b.4 is the connection. A bridge program that ships with the app is a local tool server for an AI app on the same PC: Claude Desktop gets it as a connector file the app hands out, Claude Code through a command the app shows. The bridge hands each call to the app over a named pipe that is there only while a session is under way, with a new name and a new key for each session; each side proves that it holds the key, and the key is never sent. The window of a session shows which program is connected. The build was tried with tests that stand in for an AI app. On first use the project owner found three faults, which are fixed, and then connected Claude Desktop to a session and used it. Claude Code, with the connector its command added, then called all eight tools against a session, and the proposals it filed reached the inbox.

Part 4b.5 is the measurement. A tool writes 90 records of 30 made-up people from the cases of part 4.1, shown as the AI's tools show them, for an AI to judge offline, and scores the answers with the app's own check of a proposal, beside the matching engine on the same records. In a first run with Claude Sonnet 5.5, made by the primary agent with a subagent that saw only the file of cases, the AI called 29 records a fit and 27 were right; the engine called 24 strong and 22 were right. The wrong ones of both are two namesakes that nothing in a record tells apart. The AI said "may fit" to 11 records of other people, the engine to 2. The project owner can repeat the run in Claude Desktop with the same file; one run on 90 made-up records shows little about real records.

Part 4b.6 is route C. Starting a session, the user can pick their own Anthropic API key instead of an AI app on the PC; the app then calls the Messages API itself, and the pipe of part 4b.4 is not opened. The key is kept encrypted with the National Archives key's method and goes only to Anthropic's address. Every tool call goes through the same session checks. A dollar cap the user sets is checked before each request against the most it could cost, besides 30 responses and 20 minutes a run, and the window shows tokens and an estimated cost from a dated price table. It has not yet been tried with a real key.

Decided while building part 4b.4, open to change by the project owner:

- **The app listens only during a session,** with a new key each time.
- **Claude Code needs Node.js 18 or later on the PC;** Claude Desktop brings its own.
- **A session lasts two hours at the most,** and a call that fails its check does not keep it alive.

Decided while building part 4b.3, open to change by the project owner:

- **The assistant is visible before an AI can be connected,** with the plain statement that none can be yet.
- **Proposals of earlier sessions stay** until the tree closes or the assistant is turned off.
- **A reason whose quote the app did not find is counted, and its words are not shown.**
- **No service is ticked to begin with** when a session is set up.

Decided while building part 4b.2, open to change by the project owner:

- **During a session an AI may read every person of the open tree who is not living,** not only the people of the session, because judging a record needs the relatives. Questions to a service are for the people of the session only.
- **A session does not tell an AI which generation a person is of,** so that a session started from a living person says nothing of them.
- **Where the tree has no year for a person, a year asked for must lie at least 100 years back.**

Decided by the project owner on 2026-11-14:

- **Services at first:** Open Archives, Wikidata and WikiTree. Open Archives' page for AI agents allows it in words, and Wikidata's structured data is in the public domain. WikiTree's policy pages refuse automated readers; the project owner read them in a browser, found no rule on use by an AI, for it or against it, and decided later the same day to allow it. WikiTree itself was not asked.
- **The user starts every session** in the app, for one person or up to three generations, with 10 requests per service (30 at most) and a Stop button.
- **The AI may choose search words** within limits, and every question is shown as it is asked.
- **Proposals stay in memory** until the user keeps one.
- **The activity log** holds what was asked and which records were read, not their text, for 90 days.

## What Phase 0 delivered

- A pnpm monorepo with four packages: the desktop app, `core`, `db` and `connectors`.
- An Electron window that runs sandboxed and shows a system check.
- SQLite with full-text search working inside the packaged app.
- Manifests for eight data sources, each recording its rate limit and terms.
- 21 unit tests and 7 end-to-end tests. The end-to-end tests run against both the production build and the packaged app.
- A Windows installer (NSIS, 64-bit, unsigned) built by `pnpm package` and by CI.

Not done in Phase 0:

- The installer is unsigned, so Windows SmartScreen warns when it is run. It has the RulZ icon since part 6.0; signing is a decision of the project owner, since no signature removes the warning at once.
- No release was published in Phase 0. The first, [0.9.0](https://github.com/speedyrulz/rulz-kinspora/releases/tag/v0.9.0), came with part 6.5 on 2026-11-16.

## Waiting on outside parties

| Item | State | Needed for |
| --- | --- | --- |
| FamilySearch developer application | Submitted 2026-11-11. Answered 2026-11-13: no access for an open-source project | Nothing: the connector is dropped |
| US National Archives Catalog API key | The project owner has one since 2026-11-13. Every user of the app enters their own | Nothing more |
| An answer from the US National Archives on whether a citation may keep a description's title | Not yet asked | A fuller citation of an Archives result |
| Anthropic's confirmation that this app may start the user's own Claude Code | Not yet asked | Route B of the AI assistant only (Phase 4b) |
| Keys for Trove and DigitalNZ | Each user applies for their own, if they want one; the app works with Papers Past without a key. Geni is a link only; DPLA and Europeana were left out | Phase 5 (part 5.4) |
| Microsoft Store developer account | Not needed: no Store build for now (decided 2026-11-15) | Later, if ever |

Nothing in Phases 1 and 2 depends on any of these.

## Decisions

| Decision | Outcome |
| --- | --- |
| Stack | Electron, TypeScript, React, SQLite |
| Open source or private | Public on GitHub under the MIT license (2026-11-11) |
| Apply to FamilySearch | Applied (2026-11-11). No access was given, and the Family Tree connector was dropped (2026-11-13) |
| AI assistant routes | Route A first, then C; B only if Anthropic confirms it (2026-11-11) |
| Region priority, which sets the order connectors are built | The default stands (2026-11-13): United States, then Netherlands, United Kingdom and Ireland, Australia and New Zealand |
| Whether the GeoNames place list is shipped with the app or downloaded by the user | Downloaded by the user on first use (2026-11-13), and built that way the same day. Its licence is CC BY 4.0, confirmed from GeoNames' own readme |
| Signing the installer | Unsigned for now (2026-11-16). SmartScreen warns on first install; the help and the release notes say what to do |
| How updates are installed | With one click (2026-11-16, which changed the earlier rule of only linking to the release): the app downloads the installer from GitHub, checks it against the release's checksum, backs up the tree, installs and reopens. The user can say "Not now" or turn the check at start off |
| Version numbers | The first release is 0.9.0 (2026-11-16). From then on every finished change is released: a patch number for a fix, a minor number for a feature |
| Where map tiles come from | Nowhere (2026-11-13). The map is drawn from Natural Earth's public-domain outlines, which the app ships with, and asks nothing of the internet. A detailed map can be added later as a download, never as a service that is asked while the user looks |
