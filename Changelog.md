# Changelog

Newest first. An entry is added after every push or merge to `main`.

## 2026-11-16

### Release 0.9.1: every file of a release on one release

Pull request [#2](https://github.com/speedyrulz/rulz-kinspora/pull/2), merged as [`992d6e7`](https://github.com/speedyrulz/rulz-kinspora/commit/992d6e7). Released as [0.9.1](https://github.com/speedyrulz/rulz-kinspora/releases/tag/v0.9.1).

- **The problem.** electron-builder uploads the installer, its `.blockmap` and `latest.yml` in parallel, and each upload that finds no release for the tag makes one. 0.9.0 got two: the published release without its `.blockmap`, and a hidden draft holding it. The `.blockmap` was copied onto the published release by hand.
- **The fix.** The release workflow now creates the draft release, with its title and notes, before electron-builder uploads, so every upload finds it. Before publishing it checks that exactly one release for the tag holds the installer, its `.blockmap` and `latest.yml`, and otherwise stops without publishing.
- **The app is unchanged.** 0.9.1 is the first version an installed 0.9.0 can update to with one click.

### Release 0.9.0: help, a privacy statement and one-click updates (part 6.5)

Pull request [#1](https://github.com/speedyrulz/rulz-kinspora/pull/1), merged as [`46c6845`](https://github.com/speedyrulz/rulz-kinspora/commit/46c6845). Released as [0.9.0](https://github.com/speedyrulz/rulz-kinspora/releases/tag/v0.9.0), the first public release.

- **The first release on GitHub.** Download `RulZ-Kinspora-Setup-0.9.0.exe` from the release page. The installer is unsigned, so Windows SmartScreen warns the first time: choose More info, then Run anyway.
- **One-click update.** At start the app says when a newer release is out, with "Update now", "Not now" and a switch to stop checking at start; "Check now" is in the App updates panel. Update now downloads that release's installer from GitHub only, checks its size and SHA-512 against the release's `latest.yml` (and again just before it runs), waits while an import, a pack install, an AI session, a place-list download or a record run is under way, backs up the open tree, then installs and reopens the app. A failed backup stops the update. Only an installed copy updates itself. The next start says whether the update went in.
- **Help in the app.** A Help button in the top bar and on the start screen: starting out, importing from Ancestry, what leaves your PC, living people, packs, the AI assistant, backups, updates, uninstalling, the SmartScreen warning and privacy.
- **A privacy statement**, [`docs/PRIVACY.md`](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PRIVACY.md), naming every host the app asks and every link it opens. A test fails when a source's manifest or a fixed address of the app names a host the statement does not.
- **Release notes** in [`docs/RELEASE-NOTES.md`](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/RELEASE-NOTES.md), and screenshots of a made-up family in the README.
- **Releases are now made by the tag.** The release workflow builds the installer, uploads it with its `.blockmap` and `latest.yml`, and publishes the release with that version's section of the release notes. From now on every finished change is released as a new version.
- **Tests no longer ask GitHub.** The end-to-end tests point the update check at a dead local address; since part 6.4 they had sent a real check to GitHub. Unit tests get 30 seconds each on CI instead of 5, since GitHub's Windows runners sometimes stall.
- **Checked:** 2,187 unit tests and 69 end-to-end tests pass, and the CI installer test installs 0.9.0, upgrades to a test 0.9.1 with the updater's own arguments, sees the app reopen by itself, keeps the profile, a tree and packs byte for byte, and uninstalls. Codex and a Sonnet agent reviewed the change; every real finding was fixed.
- **Not yet tried:** a real update from one installed release to the next, first possible from 0.9.0 to 0.9.1.

### A new look: the RulZ design guide

Commit [`e2cf3e6`](https://github.com/speedyrulz/rulz-kinspora/commit/e2cf3e6).

- **The whole app follows the RulZ design guide,** the look all RulZ apps share: black and red, the guide's colours, 14 px Segoe UI text, buttons in its variants with one red button for the main action of each screen, badges that always carry a word, chips, progress bars and Lucide icons.
- **Dark by default, light when you want it.** A Sun or Moon button in the top bar and on the start screen switches the theme. The choice is kept, and the window's title bar follows it.
- **A slim top bar** holds the tree's name, the search field (Ctrl F) and Undo, Redo, updates and theme buttons; the other commands sit in a bar under it. The start screen opens with the guide's banner.
- **Dialogs** have a title bar with a close button, a body that scrolls and their buttons at the bottom. Escape on a dialog opened over another now closes only the top one, and a dialog cannot be closed while it is saving.
- **App updates** open from a button in the top bar; a thin notice shows only when a new version is out.
- **Still accessible.** Where the guide's colours would fall below WCAG AA, the app uses stronger ones: firmer edges on fields, checkboxes and chart boxes, a darker red under the pointer, a darker green and amber in the light theme. The accessibility test now really runs in the dark theme too (before, the test tool forced the light one). 2,089 unit tests and 64 end-to-end tests pass. A review by Codex found two problems, both fixed.

### Accessibility (part 6.3)

Commit [`9aabe6f`](https://github.com/speedyrulz/rulz-kinspora/commit/9aabe6f). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43868488492) passed, including the installer test.

- **The keyboard reaches everything.** Every control can be reached with Tab and shows a clear focus outline. Escape closes a dialog, and the focus goes back to the button that opened it. When a button or row you were on disappears (you delete a row, or a search result moves to the inbox), the focus moves to the next sensible place instead of being lost. The app never moves the focus away from where you are working.
- **A screen reader can follow it.** Buttons that appear many times say what they act on ("Remove" says which source), with their visible words first. Tables and lists have names. Progress, counts and "searching" are read out when they change, but not on every keystroke, every step of a download or every word the AI writes; the AI's answer is announced once it is finished.
- **Each chart has a text outline**, a list of the people in it in the chart's order, under the chart. Choosing a name moves the chart to that person, as clicking the box does.
- **Windows high contrast** keeps the borders of buttons, fields and chart boxes, and shows the selected person, pressed buttons and the chosen place on the map in the system highlight colour. Male and female chart boxes, otherwise told apart by colour, have a different edge (solid or double).
- **Text at 200%** fits the window without scrolling sideways, and with reduced motion turned on in Windows nothing moves.
- **How it was checked:** a new end-to-end test runs the axe accessibility checker on each main screen and dialog in the dark and the light theme and fails on any serious or critical finding; it checks high contrast and reduced motion, walks through the app with the keyboard only and checks where the focus is after each step, and checks 200%. 2,084 unit tests and 64 end-to-end tests pass. A review by Grok found eight problems, among them the focus being pulled back to a chart from the search box when the chart finished loading, and three tests that would have passed with the feature broken; all were fixed.
- **Not yet done:** a check with Narrator, the screen reader of Windows, by a person; the checklist is in `docs/ACCESSIBILITY.md` in the repository. The markers on the map are mouse-only (the numbered list under the map works with the keyboard), and saved PDFs are not tagged for screen readers.

### Charts and the Ahnentafel saved and printed, and a new-version notice (parts 6.2 and 6.4)

Commit [`a1bfb66`](https://github.com/speedyrulz/rulz-kinspora/commit/a1bfb66), with [`b3a3d65`](https://github.com/speedyrulz/rulz-kinspora/commit/b3a3d65) before it, which records the owner's decisions and makes room for the update check, and [`be44215`](https://github.com/speedyrulz/rulz-kinspora/commit/be44215) after it, which makes one new test fast enough for the CI machine (it made 1,001 people one at a time and ran past the time limit). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43814234209) passed, including the installer test.

- **Charts can be saved and printed (part 6.2).** "Save or print..." on the chart view saves any of the four charts as a picture (SVG) or a PDF, or prints it, whole, on one page of A4 or Letter. You choose how many generations: ancestors up to 5, hourglass up to 4, descendants up to 6, fan up to 7. A chart that would print too small to read, or a family too large to show whole, is refused with "choose fewer generations".
- **The Ahnentafel (part 6.2).** A new report on a person's page lists their ancestors by number, up to 10 generations: the person is 1, a person's father is twice their number and their mother twice plus one, where the parents are recorded in that order. Someone who is an ancestor by two lines is written out once, and the other number says "see" and the first.
- **Living people stay hidden in both**, as in the family group sheet: a living person shows only as "Living", a chart or Ahnentafel of a living person is refused unless you tick "include living people", and the report says how many entries show "Living". A living person who appears twice is shown as two separate "Living" entries, with nothing that says they are one person.
- **The app says when a new version exists (part 6.4).** Shortly after it starts, and when you press "Check for a new version" in the "App updates" panel, the app asks GitHub for the newest release's version number. If it is newer, it says so and offers a button to the release page. It downloads and installs nothing, by the owner's decision while the installer is unsigned. The start-up check can be turned off, waits while an import, a data-pack job or an AI session is running, and a version you dismiss is not shown again at start-up. Only the request itself leaves your PC. Behind a proxy server the check does not get through, and says so only when you started it.
- **How it was checked:** 2,084 unit tests, including a leak test that puts a marker word in every field of the living people and checks none reaches a chart, an Ahnentafel, a PDF footer or a file name; and 58 end-to-end tests, including saving the biggest chart of each kind and counting one page, and an update check against a stand-in feed on the PC, never GitHub. Reviews by Codex and Grok found that the update check as first written would have failed on every real release, because Electron's own request function stops at GitHub's redirect; it now uses Node's, which was checked against GitHub. They also found that a living person who is an ancestor twice was shown as "Living, see 3" and counted once, which would have told the reader the two entries were one person; both were fixed. Printing on a real printer is not yet proven.

## 2026-11-15

### The repository is renamed rulz-kinspora

Commit [`39cc7ff`](https://github.com/speedyrulz/rulz-kinspora/commit/39cc7ff).

- **The repository and its wiki moved to `speedyrulz/rulz-kinspora`.** GitHub forwards the old address, so old links and clones keep working; a clone can be pointed at the new address with `git remote set-url origin https://github.com/speedyrulz/rulz-kinspora.git`.
- **What changed in the code:** the draft releases upload to the new repository, and the link the app sends with its requests to record sources names the new address. The links in the README and in this wiki point to the new address.
- **Kept on purpose:** the names the app and the AI connector use to talk to each other on your PC, so a connector set up before the rename keeps working.

### RulZ Kinspora: the new name, part 6.0 and part 6.1

Commit [`60641cd`](https://github.com/speedyrulz/rulz-kinspora/commit/60641cd), with two fixes found by CI: [`bb498ca`](https://github.com/speedyrulz/rulz-kinspora/commit/bb498ca) formats a test, and [`27ab070`](https://github.com/speedyrulz/rulz-kinspora/commit/27ab070) makes the installer test pass its options to electron-builder, which had ignored "publish never" and tried to publish. The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43785573453) passed, including the first run of the installer test: version 0.1.0 installed, 0.1.1 installed over it, and the uninstall all kept the stand-in profile, tree and packs.

- **The app is now called RulZ Kinspora.** Your settings, trees and data packs carry over. The settings folder is renamed at the first start; if the old app still has it open, the old folder is used and the rename is tried again at the next start. Trees are never moved: if `Documents\RulZ Ancestry` exists, new trees still go there. Nothing is copied, merged or deleted. An AI connector set up before the rename still finds the app. The GitHub repository was renamed to match afterwards (see the entry above).
- **The RulZ look:** the RulZ logo on the start screen, the RulZ icon on the window, the taskbar and the installer, and black and red colours in a dark and a light theme that follow Windows. Red text is a little lighter on dark and darker on light, so it stays easy to read. The name and logo are not covered by the MIT licence (see `LOGO-NOTICE.md`).
- **Release groundwork (part 6.0):** one version number, checked in CI and against the release tag; a tag builds the installer and uploads it to a draft GitHub release. The installer no longer lets you choose its folder, since a folder that holds your trees could have been removed by an uninstall. A new CI job installs the app on GitHub's Windows machine, installs a newer build over it, uninstalls it, and checks that a stand-in profile, tree and packs folder are still there. It refuses to run on a PC that already has the app or its data.
- **The family group sheet (part 6.1):** a button on a person's page makes a sheet of one of their families: the partners, their parents, the children, events and sources. You can preview it, save it as a PDF or a web page, or print it, on A4 or Letter. A living person shows only as "Living", with nothing else; what is recorded of a couple is left out when a partner is living; notes, source texts and pictures are left out and counted, since they may name someone living. A tick box includes living people. A sheet of a family whose partners are all living is refused. The PDF is made in a hidden window that runs no script and can fetch nothing.
- **Why living:** a person's page now says why they are taken to be living or not, such as "death recorded" or "born more than 110 years ago".
- **How it was checked:** about 2,000 unit tests, including one that puts a marker word in every field of the living people and checks none reaches a report, and 53 end-to-end tests. Reviews by Codex and Claude Sonnet agents found that Electron makes an empty settings folder under the new name before the app starts, which would have hidden the old settings; that was fixed before the commit. Printing on a real printer is not yet proven.

### Phase 6 planned: a GitHub-only release

Commit [`66097f9`](https://github.com/speedyrulz/rulz-kinspora/commit/66097f9). A change to the plan only; no code changed.

- **The app will be released on GitHub only.** The project owner decided on 2026-11-15 that there is no Microsoft Store build for now. What was found about a Store build is kept in the plan for later.
- **Six parts:** 6.0 the installer and release groundwork (an app icon, one version number, draft releases built on a tag, and a test that an update and an uninstall keep your trees, settings and packs); 6.1 the groundwork for reports and the family group sheet; 6.2 saving the four charts, and the Ahnentafel; 6.3 accessibility; 6.4 updates; 6.5 the user guide, a privacy statement and the first release.
- **Living people stay out of every report** unless you ask for them. A living person keeps their place as "Living" with nothing else; what is said of a couple goes when either partner is living; notes, citation texts and pictures are left out, since they may name someone living; and a report about a living person is refused.
- **Found while planning:** letting the installer choose its folder could put the app inside the folder where trees are kept, so that an uninstall removes them. Part 6.0 tries this and closes it.
- **No signature removes the Windows SmartScreen warning at once,** so the installer stays unsigned for now and the guide explains the warning. While it is unsigned, the plan recommends that the app only says a new version exists and links to it.
- **Decisions waiting on the owner:** signing, the first version number, which reports come first, how a living person is shown, how updates behave, and the name.
- **How it was planned:** design views from Codex and a Claude Sonnet agent, a check of the facts against Microsoft's and Electron's documentation, and a read by Claude Fable 5.2, whose findings were checked against the code and taken.

### Part 5.4: Papers Past, Trove and a link to Geni

Commit [`3b19a8d`](https://github.com/speedyrulz/rulz-kinspora/commit/3b19a8d). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43772319570) passed.

The words search of a person's record search window now also asks two newspaper archives: Papers Past (New Zealand) and Trove (Australia). A new link opens Geni's search in your browser.

- **Papers Past,** through the DigitalNZ API, works without a key. Without one, it is asked through an allowance that DigitalNZ shares among everyone who sends no key, so the app sends at most 200 such requests a day from one PC. You can add a free key of your own; it is kept encrypted by Windows, sent only in a request header, and never shown back to the window. A saved key that cannot be read stops the search rather than falling back to the shared allowance.
- **Trove** needs a key of your own, which the National Library of Australia gives out for free on application (it takes about a week). Until a key is added Trove is off, and the window links to where to apply. Trove's credit links to its own site.
- **Citations keep no article text:** the heading, the newspaper, the date, the page and the link. A Trove result shows a short snippet, which is never kept, also not when a result is kept for later or turned down. A Test button tries a saved key with one fixed word, which sends nothing about anyone.
- **What is sent:** the words and the years, and your key where one is saved. The US state of the form goes to the Library of Congress only. Nothing is sent for anyone who may be living, and neither source is used by searches of several people or by the AI assistant. A range of years in which an archive holds nothing is refused with a message instead of searching every year. The record search notice is now version 7.
- **Geni** is a link only: the app never asks Geni. It sends the first and last name to Geni's own search in your browser, and is refused for anyone who may be living.
- **Left out:** Europeana, Gallica and the Digital Public Library of America.
- **Reviews:** the build plan read by Claude Fable 5.2 (all changes taken); built by Claude Sonnet agents (the key handling, Papers Past and the Geni link, the main process), Codex (Trove) and Grok (the window); reviewed by Codex and Grok. All five findings were real and fixed, one found by both. 1,954 unit tests and the end-to-end tests pass in the built and the packaged app, with the network stood in for. Not yet tried: a live call to either archive (the request and answer shapes come from their documentation), and Geni's search page for a visitor who is not logged in.

### Part 5.3: the 1950 census areas pack

Commit [`2bf0efb`](https://github.com/speedyrulz/rulz-kinspora/commit/2bf0efb). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43748948135) passed.

You can now install a state of the 1950 US census as a pack, browse its enumeration districts on your PC, and look at and cite a census page.

- **"1950 US census" under "Add a pack".** Nothing is asked until you press its button. It lists the states and territories in the National Archives' public bucket (`nara-1950-census.s3.us-east-2.amazonaws.com`) with the download size, about how large the pack will be (about 1.5 times the download) and Install, Update or "up to date". As with Open Archives, what you saw is what is installed, and the listing is held 15 minutes.
- **A "1950 census" panel in a person's record search window.** Choose a state, a county, then a district from a list you can filter by its description and page through; a district shows its full description and its pages. Browsing reads only the pack on your PC.
- **Viewing a page** asks the bucket for that one image and nothing about the person, after the search notice is agreed (now version 6, which names the bucket). The image is shown in the app and never saved. Browsing, viewing and citing work for every person of the tree, including someone who may be living, since nothing about them is sent.
- **"Cite this page"** cites only the page on screen: the 1950 census as the source, a page reading state, county, district, image and roll, and the image's own address. If the pack was replaced or removed meanwhile, the app asks you to choose the district again rather than mix two versions.
- **NARA's name search** is a new link to the National Archives' 1950 census site, which the app never asks itself. It sends only the name, is listed only for someone born in 1950 or earlier or with no known birth year, and is refused for anyone who may be living. An "Open at NARA" button opens a district there.
- **Reviews:** the build plan read by Claude Fable 5.2 (nine changes, all taken); built by a Claude Sonnet agent (pack, browsing, page image, citing), Grok (the name-search link) and Codex (the window); reviewed by Codex, Grok and a Claude Sonnet agent, with a second round on the fixes. Every finding was checked against the code; those turned down are explained in the plan. 1,893 unit tests and the end-to-end tests pass, including install, browse, a page and a citation in the packaged app with the network stood in for. Not yet tried: a real state file from the bucket, the two NARA addresses (read from the site's code, not tested), and clicking through the panel in the app.

### Part 5.2: Open Archives packs

Commit [`eba53a1`](https://github.com/speedyrulz/rulz-kinspora/commit/eba53a1). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43736280445) passed.

You can now add a data pack: an archive of Open Archives, downloaded once and searched on your PC with no internet.

- **"Add a pack" in the Packs window.** Nothing is asked of the internet until you press "Look up Open Archives' archives". The list holds only the archives Open Archives offers under CC0. Choosing one shows its files and their sizes, the download size, about how large the pack will be once built, and the free space, then Install, Update, or "up to date". The window says which two addresses are asked (`openarchieven.nl`, and its file host for the sizes); nothing about you or your tree is sent.
- **What you saw is what is installed.** An archive's description is held for 15 minutes and is the only thing that can be installed; after that the window asks you to look again. A file that changed since it was listed stops the install and keeps the pack you had. An archive's page must say CC0 in every licence link on it.
- **One record, found two ways.** A record you kept or turned down online counts as kept or turned down when the same record turns up in a pack, and the other way round, for that person of your tree only. Merging two people keeps the marks of both forms.
- **Reviews:** the build plan read by Claude Fable 5.2 (thirteen changes, all taken); built by a Claude Sonnet agent, Codex and Antigravity; reviewed by Codex (six findings) and Grok (six findings, one shared), all fixed. 1,801 unit tests and the end-to-end tests pass, including an install in the packaged app with the network stood in for. Not yet tried: a real download from Open Archives, and clicking through "Add a pack" in the app.

### Part 5.1: the pack manager

Commit [`68b89a1`](https://github.com/speedyrulz/rulz-kinspora/commit/68b89a1). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43729887015) passed.

The machinery for data packs: open datasets built into an index on your PC and searched with no internet. There is no button to add a pack yet; the list of Open Archives' archives to choose from comes in part 5.2.

- **A pack is its own file,** apart from your tree, opened read-only and searched in the background so the app does not stall. Each search has a limit and can be stopped at once.
- **Installing a pack** checks the free space before and after the download, builds the pack in the background, checks it, and only then puts it in place of the old one; if anything fails, the old one stays. Removing a pack never waits on a search. At start the app clears what an interrupted job left behind, touching only its own files in the packs folder.
- **The packs folder** is in the app's own profile while the app is not installed, and in the local (not roaming) application data folder once it is.
- **A pack is a source in the record search,** searched on your PC with nothing sent anywhere. Of a record it shows only the person whose name fits, and, like the live search, nobody from a record of the last 110 years. A result you keep, turn down or cite is kept under Open Archives, cited with the day the pack was downloaded, so the citation still reads once the pack is gone. Searches of several people at once and the AI assistant do not use packs.
- **A "Packs" window** lists the packs on this PC with their size and licence, the folder and its free space, and a job under way, which can be cancelled; a pack can be removed.
- **Reviews:** the build plan read by Claude Fable 5.2 (twelve changes, all taken); built by Claude Sonnet agents and Antigravity; reviewed by Codex (nine findings) and Grok (three findings), all fixed with a test each. 1,747 unit tests and the end-to-end tests pass, including a pack search in the packaged app. Not yet tried: a real download, quitting during a job, the installed app's folder.

### Phase 5 planned: data packs

Commit [`f92ddbe`](https://github.com/speedyrulz/rulz-kinspora/commit/f92ddbe). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43720315933) passed.

A plan, no code. Phase 5 adds data packs: open datasets you choose to download, built into an index on your own PC and searched with no internet.

- **The 1950 US census has no name list to download.** The National Archives' public copy holds the page images, maps and a list of enumeration districts per state; its name search is on its website only. So the 1950 pack will hold the census areas, to browse by state, county and district and open a page's image when you ask, and a button will open the National Archives' own name search for the selected person.
- **Open Archives packs** are picked one archive at a time, with the download size and an estimate of the pack's size shown first. Their dumps are CC0. The live Open Archives search stays, and a record found both ways counts as one.
- **How packs work:** each is its own database file, built on your PC from the source's files (the project hosts nothing), kept apart from your tree and searched in the background so the app does not stall. Free space is checked before and during a build, an update replaces a pack only once the new one is checked, and a citation keeps its own text and link, so it still reads after its pack is removed.
- **Part 5.0, a test on two small real Open Archives files,** showed that a dump's record is the same record the live search returns, that its files hold one line per record rather than per person, and that a name search in a pack takes a millisecond or two. The largest archives may make packs of tens of gigabytes.
- **Reviews:** design views by Codex and Grok, facts checked by a Claude Sonnet agent, the plan read by Claude Fable 5.2, which found eight changes, all taken.

### Part 4b.6: route C, your own Anthropic API key

Commit [`ed38634`](https://github.com/speedyrulz/rulz-kinspora/commit/ed38634). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43714898599) passed.

The last of six parts of the AI assistant. The app can now run a session itself with Anthropic's Messages API, under a key you paste, over the same eight tools and the same session rules as a connected Claude app. **It has not yet been tried with a real key.**

- **Starting a session** you pick "An AI app on this PC" or "My own Anthropic API key". A session with your own key never opens the connection Claude Desktop and Claude Code use, so no other program can reach it.
- **The key** is kept encrypted for your Windows account, never shown again, and can be removed. It goes only to `https://api.anthropic.com`: the app refuses any other address and sets the key itself, so no environment variable on the PC can redirect it or swap in another key.
- **Model, effort and cap:** Opus 5.5 (default), Sonnet 5.5 or Haiku 5.5; effort low, medium or high; a cap from $0.25 to $10. Before each request the app adds the most that request could cost to what was spent, and stops if that would pass the cap. A run also stops at 30 responses or 20 minutes. No request is retried.
- **On screen:** tokens and an estimated cost from a dated price table, and "the cost may be higher" when a request was cut off after it was sent. The AI's words are shown as plain text.
- **Every tool call** goes through the same checks as before; the first message to the model holds nothing of the tree. The activity log notes when a run starts (before anything is sent) and how it ended, never its text or the key. The notice is version 3, so it must be agreed to again.
- **Reviews:** planned with design views from a Claude Sonnet agent, Codex and Grok; the plan read by Claude Fable 5.2 before building, which found six holes, all closed. Built by Sonnet, Codex and Antigravity; reviewed by Codex, Grok and Antigravity, no part by its author's provider. Fixed from their findings: a variable on the PC could replace the key header, Stop did not reach a search waiting for its turn, removing the key did not stop a run, a run's last log entry could be lost on quit, and more (see part 4b.6 of the plan).
- **Not done:** a first run with a real key, Haiku 5.5 and a cap of $0.25. 1648 unit tests (1550 before).

### Part 4b.5: the AI measured beside the engine

Commit [`724f7d9`](https://github.com/speedyrulz/rulz-kinspora/commit/724f7d9). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43682650389) passed.

The fifth of six parts of the AI assistant. A tool in `packages/ai` measures how well an AI judges whether a record is of a person, on made-up cases, beside the app's own matching engine. Nothing in the app uses it.

- **`node packages/ai/scripts/measure.mjs export <folder>`** writes `blind.md`: 90 records of 30 made-up people drawn from the labelled cases of part 4.1, shown as the AI's tools show them, with instructions and the form of the answer. The labels go into `key.json`, which the AI must not see.
- **`score <folder> <answers file>`** holds every answer to the app's own check of a proposal (a made-up quote is dropped, a verdict nothing stands behind is refused) and writes the AI's figures beside the engine's on the same records.
- **First run, Claude Sonnet 5.5** as a subagent that saw only `blind.md`:

| Level | AI right of shown | Engine right of shown |
| --- | --- | --- |
| "fits" / strong | 27 of 29 | 22 of 24 |
| "fits" or "may fit" / possible | 46 of 57 | 46 of 48 |

  Both find every record of the person at the second level. The wrong strong fits of both are two namesakes born in one year in one town, which nothing in a record tells apart. The AI says "fits" more often where it is right, and "may fit" to more records of other people (brothers and sisters, people of the same given name).
- **Reviews:** built by a Claude Sonnet subagent, reviewed by Codex and Grok. Fixed from their findings: the answer list was read up to the last bracket of the whole answer, so text after it could break the scoring or be scored in its place; answers that name the person as `personId`, as the app's tool does, were not read; the first proposal for a record counted where the app keeps the later one; missing answers were counted as disagreements; the instructions lacked the rule on texts that seem to give orders; a small set could come out larger than asked. Turned down: that some kinds of made-up record always carry the same label. That is a limit of the set, and the judge does not see the generator.
- **Not done:** the project owner's run in Claude Desktop with the same file. One run on 90 made-up records shows little about real records. 1550 unit tests (1526 before).

### Proposals from Claude Code reach the inbox

Commit [`aeefa4d`](https://github.com/speedyrulz/rulz-kinspora/commit/aeefa4d) (documents only). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43679349308) passed.

`propose_match` was called from Claude Code in a second session, for three people. `docs/PLAN.md` (part 4b.4, "Tried with Claude Code") and the README now say so:

- **Refused, each with its reason:** a proposal whose every quote was made up, a verdict "fits" with only a reason against, a reference no answer gave, a person the session is not for, and a record found for another person of the session.
- **Filed:** two proposals. From one, a made-up quote was dropped and its other reasons kept. A second proposal for the same record took the place of the first. The project owner saw both in the inbox as filed.
- **Seen on the way:** WikiTree's search of a common name is loose. It gave given names that only look alike, 335 results in all, so an AI has many results that do not fit to weigh.

## 2026-11-14

### Calls from Claude Code reach a session

Commits [`5e2712c`](https://github.com/speedyrulz/rulz-kinspora/commit/5e2712c) and [`f926111`](https://github.com/speedyrulz/rulz-kinspora/commit/f926111) (documents only). The CI run of the first was cancelled by the second push; the [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43678490490) of the second, which holds both, passed.

The connector that the app's command added to Claude Code was called from a Claude Code session while the project owner had a session under way in a copy of the app started from its source code. `docs/PLAN.md` (part 4b.4, "Tried with Claude Code") and the README say what was seen:

- **The seven tools that read answered as the rules say.** A child who may be living stood as "Living person" and nothing more, and the search of the tree did not list them.
- **`search_records` refused** a name unlike the tree's, a person the session is not for, a year far from the tree's and a source the session does not ask, each with its reason and none of them counted.
- **Questions were counted once each,** and the same question asked again came from the earlier answer without being counted.
- **Not tried:** `propose_match` from Claude Code, how the window of the session showed the connection, and the research instructions, which Claude Code did not hand to the session as a tool.

### Two lines of the plan brought in step

Commit [`a3d7d16`](https://github.com/speedyrulz/rulz-kinspora/commit/a3d7d16) (documents only). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43677446038) passed.

Under "Not done" of part 4b.4, `docs/PLAN.md` still said that the bridge was never tried with Claude Desktop or Claude Code, and that the connector file finds an installed copy only. Later lines of the same list said otherwise. The two lines now say what is known:

- **Tried:** Claude Desktop takes the connector with its "Data folder" left empty and reaches a copy of the app started from its source code.
- **Still open:** whether a call from Claude Code reaches a session, which Node.js Claude Desktop runs the bridge with, and how either app shows the research instructions.

No other page of this wiki carried the old wording.

### The connection was tried with Claude Desktop

Commit [`aeb0b75`](https://github.com/speedyrulz/rulz-kinspora/commit/aeb0b75) (documents only). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43671438072) passed.

After the three fixes below, the project owner connected Claude Desktop to a session and used it: the connector installed from the app's file, with its "Data folder" left empty, reached a session of a copy of the app started from its source code. The README and the plan no longer say that the connection was never tried with Claude itself.

Still not tried: calls from Claude Code (its command added the connector). Which tools were called, and how the research instructions showed in Claude Desktop, was not written down.

### The connector finds a copy started from the source code

Commit [`0e79977`](https://github.com/speedyrulz/rulz-kinspora/commit/0e79977). Its own CI run was cancelled by the next push; the [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43671438072) of the commit after it, which holds the same code, passed.

Found by the project owner on first use with Claude Desktop: the connector was installed with its "Data folder" left empty while the app ran from its source code. The bridge looked in the folder of an installed copy only, and told Claude that no session was under way though one was.

- **Told no folder, the bridge now looks in two places:** where an installed copy keeps its data, and then where a copy started from the source code does. It takes the first session that takes it; a file left by another copy does not stand in the way.
- **Where both copies have a session at once,** the installed one is taken. The "Data folder" setting of the connector, and the folder the command for Claude Code names, decide otherwise.

This first use also showed that Claude Desktop installs the connector with the setting left empty, lists its tools and starts the bridge. A Claude Opus subagent reviewed the change and found nothing serious. 1526 unit tests (1524 before).

### Installing the connector file in Claude Desktop

Commit [`bdc3b8c`](https://github.com/speedyrulz/rulz-kinspora/commit/bdc3b8c). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43669629621) passed.

Found by the project owner on first use: a double click on the connector file did nothing, since Windows knew no program for it (the packaged Claude Desktop had registered none).

- **The window of the AI assistant now names the ways that work from inside Claude Desktop:** drag the file into its window, or choose it under Settings, Extensions, Advanced settings, "Install Extension".
- **The connector can find a copy of the app that keeps its data in another folder,** such as a copy that is not installed. It has one optional setting, "Data folder", and the window of such a copy names the folder to choose. An installed copy leaves it empty.

Not tried: whether Claude Desktop accepts the connector with that setting left empty. 1524 unit tests (1521 before).

### The command for Claude Code is put right

Commit [`e20720c`](https://github.com/speedyrulz/rulz-kinspora/commit/e20720c). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43668530340) passed.

The command the AI assistant shows for Claude Code had the name of the server after `--env`. That option takes several values, so Claude Code read the name as one more of them and refused the command ("Invalid environment variable format"). Every copy of the app that keeps its data outside the usual folder has `--env` in its command, which is every copy that is not installed. The project owner found it on first use; no review had, and no test had run the command.

The name now stands before the options: `claude mcp add rulz-ancestry --scope user --transport stdio "--" node "<path>\bridge.cjs"`, as tried with Claude Code 2.1.323. The command is made by a function of its own with unit tests. 1521 unit tests (1517 before).

### The bridge from an AI app to the optional AI assistant (Phase 4b, part 4b.4)

Commit [`217150a`](https://github.com/speedyrulz/rulz-kinspora/commit/217150a). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43664631814) passed.

The fourth of six parts of the AI assistant. Claude Desktop and Claude Code on the same PC can now reach a session the user started. **This was tried with tests that stand in for an AI app, and not yet with Claude Desktop or Claude Code themselves.**

- **A bridge program** ships with the app: a small local tool server (Model Context Protocol, over standard input and output) that an AI app starts. It lists the eight tools and the research instructions, and hands every call to the app. It holds no tree, no record and no rule of its own.
- **The app listens only while a session is under way,** on a named pipe of the PC with a new random name and a new key for each session. Both are in a file in the app's data folder for as long as the session lasts. Outside a session there is no pipe, no key and no file.
- **Each side proves that it holds the key, and the key never crosses the pipe** (HMAC-SHA256 over the side, the name of the pipe and a fresh random number of each side). The app says nothing on a connection before it was sent a greeting; the bridge sends no call to anything that has not proved itself.
- **For Claude Desktop** the assistant's window hands out a connector file (`.mcpb`) that the user opens once. **For Claude Code** it shows a command to copy, which needs Node.js 18 or later on the PC.
- **The window of a session shows which program is connected,** by the name it gave itself, and the activity log notes each connection.
- **A session now ends after two hours at the latest** and when the app is closed, and a call that names no tool or sends what its tool does not take no longer keeps a session from ending for want of calls.
- **The notice is at version 2,** so it is shown again. It says how an AI app connects, and that another program running under the same Windows account could read the key during a session.

Two design views were asked for before building (a Claude Opus subagent and Codex). Three helpers reviewed the result, each without the others' views: a Claude Opus subagent, Codex and Antigravity (whose first run ended at its time limit with nothing; its second read the bridge and the pipe only). Every finding was checked against the code.

- **Fixed:** an account that can only open the pipe could hold every place to wait and keep the bridge out; the command for Claude Code had a bare `--`, which Windows PowerShell takes away before some installs of Claude Code see it; one call with an over-long name ended the connection and every other call with it; a connection that was turned away was still read; a session ended for time only when something asked, so the pipe could outlast it for a while; a program that reads none of its answers could make the app hold them without end; the connector file does not find a copy of the app that keeps its data in another folder, and the window did not say so; the bridge said "no session" when something else was the matter.
- **Turned down:** a write to the activity log can fail when the app is quitting (it is caught, and nothing depends on it); an unknown tool called outside a session is answered "no session".

Decided while building, open to change by the project owner: the app listens only during a session, with a new key each time (one design view was for listening whenever the assistant is on); Claude Code needs Node.js on the PC (no Node.js is shipped, and the app's own program is not the bridge); a session lasts two hours at the most; the switch that let a test call the tools is gone, and the end-to-end tests go through the real bridge.

Not done: nothing was tried with a real AI app, so whether Claude Desktop takes the connector file as it is is not known. Windows lets every account open such a pipe for reading, and Node.js gives no say over that; an account that only reads is told nothing. The wording of the notice and of the research instructions is for the project owner to read.

Tests: 1517 unit tests (1449 before) and 47 end-to-end tests.

### The screens of the optional AI assistant (Phase 4b, part 4b.3)

Commit [`940c407`](https://github.com/speedyrulz/rulz-kinspora/commit/940c407). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43659566952) passed.

The third of six parts of the AI assistant. The assistant can now be turned on, and a session started, watched and stopped. **No AI can be connected yet:** the bridge to an AI app is the next part, and until then nothing but a test calls a tool. The windows say so, and nothing is sent to an AI by this change.

- **A button "AI assistant" on a person's page** opens the assistant's window. Until the user agrees, it shows a notice: what an AI can read and ask and of whom, where that goes, when, what an AI cannot do, and what is kept.
- **Before a session starts** the window lists who it would be for, who is left out as possibly living, and the services an AI may ask. No service is ticked to begin with.
- **A session goes on when its window is closed.** A line above the tree says that one is under way, with "Show" and "Stop". The window shows every question that went to a service, as it was asked. A session ends when the page is loaded again, and says that this is why.
- **The AI's proposals are a third list of the inbox.** An entry shows the record as the AI was given it, the app's own label, the AI's verdict, and each reason with the words of the record it quotes. A reason that did not pass the check is counted and not shown. A proposed record can be compared, kept for later, attached as a source, turned down or forgotten.
- **A proposed record that is kept takes the AI's reasons along** into the tree's file (a new column, `record_mark.ai_json`, schema version 11), as one step that Undo takes back. When it is read back, every quote is looked up again in the kept record, so a file written by something else cannot put words beside a record as if the record said them.
- **Keeping, attaching and comparing act on the record as the AI was given it,** whatever a later search reads of the same record.
- **Proposals of earlier sessions stay** until the tree closes or the assistant is turned off (the latest 1,000 of sessions before the last one).
- **The activity log can be read on screen,** each entry as a sentence, and cleared. "Turn the assistant off" ends a session and forgets the proposals that were not kept.

Two design views were asked for before building (a Claude Opus subagent and Codex), and both reviewed the result, each without the other's view. A Claude Opus subagent wrote the windows against a contract; the primary agent wrote the rest and read the windows afterwards. Every finding was checked against the code.

- **Fixed:** a proposal about a record the tree already kept offered no way to keep what the AI said of it; a session ended by loading the page again said "You stopped the session"; the line about reasons that are not shown gave one cause where there are two; the limit of 1,000 earlier proposals was said nowhere; the list said that attaching a record keeps a proposal; the notice said the log holds "the names an AI asked with" when it also holds what an AI searched the tree for; "More" in the log could stay for good over a damaged entry.
- **Turned down:** the end of a session is logged with the count of proposals it still holds, not of those it made; the count on the "Inbox" button could differ from the list for a record whose source the app no longer knows, which a proposal cannot be about.

Decided while building, open to change by the project owner: the assistant is visible now, with the plain statement that no AI can be connected yet (one design view was for hiding it until the next part); a reason that did not pass the check is counted and its words are not shown; a proposal for someone who has come to count as living is still listed, and nothing is sent for it.

Tests: 1449 unit tests (1401 before) and 47 end-to-end tests (44 before). The wording of the notice was written by the primary agent and is for the project owner to read before an AI can connect.

### A session of the optional AI assistant (Phase 4b, part 4b.2)

Commit [`9fbd9d2`](https://github.com/speedyrulz/rulz-kinspora/commit/9fbd9d2). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43655264876) passed.

The second of six parts of the AI assistant. It has no screen and no connection to an AI yet, and nothing in the app starts a session, so the app behaves as before and nothing is sent to an AI by this change.

- **A session** is the time during which an AI may use the assistant's tools. It starts only from a list the user saw (a person, their ancestors up to three generations, who is left out as living, and the services to ask), after the user agreed to two notices. It ends when the user stops it, after 15 minutes without a call, when the tree closes, when the assistant is turned off, after 500 calls, or when its log cannot be written. Outside a session no tool gives anything.
- **Eight tools:** `get_session`, `list_sources`, `search_tree`, `get_person`, `get_relatives`, `search_records`, `get_record` and `propose_match`. None edits the tree, reads a file or fetches an address.
- **What an AI may ask a service** is limited, so that it cannot send words of its own choosing under the user's name. A name must be one the tree has for the person, or another spelling that differs by a letter or two, with nothing added. A year must lie within 10 years of the tree's. The question is checked when it is asked and again just before it is sent.
- **10 questions per service in a session,** one after the other, a second apart. A question that left counts, whatever became of it; one that never left is given back.
- **Records** are passed on only from a search of the session, under a reference that holds within it. A record kept in a tree is never read back for the AI.
- **Proposals** are checked (every reason must quote the record) and held in memory until the user decides. Nothing is written to the tree.
- **An activity log** in the app's own database holds what was asked and which records were given, never the text of a record or of a reason. It keeps 90 days, is pruned at each start of the app, and can be cleared. It does hold the words an AI asked with.

Three reviewers read the change, each without the others' views: a Claude Opus subagent, Codex and Antigravity. Every finding was checked against the code.

- **Fixed:** the check of a name let an AI's own text through (letters hung onto a word, an initial of the tree standing for any word, strung punctuation, rows of marks); a question on its way when the session ended was shown as not sent and left out of the log; a waiting question could be sent after the session had run out of time; an answer was handed over although the person had come to count as living meanwhile; the check of the years could be stretched; a reference kept its number when the record behind it read otherwise; text an AI sent in place of an id went into the log; old log entries stayed until the next entry was written.
- **Fixed after a second reading** of the check of a name, which was written anew after the reviews: characters that are not seen and letters of other scripts counted as one changed letter each, so a name could carry something hidden. Another spelling is now taken in Latin, Greek or Cyrillic letters only; in any other script a name is asked for as the tree writes it. The check as it stands now was read by nobody but the primary agent; its tests hold every case the reviews gave.
- **Turned down:** refusing a session that is started from a living person (starting from oneself is the usual case; the generations are no longer told instead); a PC clock set far ahead emptying the log; the user's own page keeping the name of someone who came to count as living.

Decided while building, open to change by the project owner: during a session an AI may read every person of the open tree who is not living, while questions to a service are for the people of the session only.

Tests: 1401 unit tests (1288 before), and the 44 end-to-end tests. The session was tried by tests only, with made-up people and made-up answers. No AI has used it yet.

### WikiTree may be passed on to the optional AI assistant

Commit [`c0a050a`](https://github.com/speedyrulz/rulz-kinspora/commit/c0a050a). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43649641368) passed.

A decision of the project owner, recorded in the code and the plan. Nothing in the app uses the AI assistant's rules yet, so nothing is sent to an AI by this change.

- **What was read:** WikiTree's app policies refuse automated readers, so no tool could read them. The project owner read them in a browser and found no rule on use by an AI, for it or against it.
- **What was decided:** to allow it on that reading. Open Archives allows it in words and Wikidata's data is in the public domain; WikiTree's pages are silent, and its manifest says so. WikiTree itself was not asked. If it states a rule against it, the setting is taken out again.
- **What is passed on of a profile:** its name, its sex, and the dates and places of its birth and death, with WikiTree's credit line and the address of the profile. The app asks WikiTree for no biography, and shows only a profile that WikiTree calls public or open and not living. Nothing more is asked of WikiTree for the AI than a search of the user already fetched.
- **Names and places are as members of WikiTree typed them,** so a remark typed into one of them goes along. Dates are written anew by the app, and the sex and the address cannot carry other text.
- **For the next part:** only a result of a search may be passed on, never a record that was kept in a tree and read back from its file, which nothing checks again. The code does not tell the two apart yet; the AI session of part 4b.2 has to.

A Claude Opus subagent reviewed the change. Taken from it: the two points above, a test that goes through the WikiTree connector (a living and a private profile are not passed on, and a biography that came unasked is not read), and more exact wording on Wikidata, whose licence allows any use but does not name AI. Nothing was turned down.

Tests: 1288 unit tests (1287 before).

### The rules of the optional AI assistant (Phase 4b, part 4b.1)

Commit [`c908ac7`](https://github.com/speedyrulz/rulz-kinspora/commit/c908ac7). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43647054939) passed: formatting, lint, type check, the unit tests, the end-to-end tests against the built app, and the installer build with the tests of the packaged app.

Phase 4b, the optional AI assistant, was planned in six parts (see the [Roadmap](Roadmap#the-optional-ai-assistant-phase-4b)), and the first is built. It is a new package, `packages/ai`, that nothing in the app calls yet: there is no screen, no session and no connection to Claude. It holds what an AI's tools will be allowed to read, and the checks of what an AI sends back.

- **Reading the tree:** a search by name, a person with their names and own events, and their parents, brothers and sisters, partners and children.
  - A person who may be living is never given: no name, id, date, place or sex. As a relative they stand as "Living person", after the relatives who are named. A search leaves them out without a count. Asked for by id, they get the same answer as someone who is not in the tree.
  - No note and no description of an event is given. A date is written anew by the app from what it reads in the text, so words typed beside a date do not go along.
  - An event of a couple is not given while the other partner may be living.
- **A record as it is passed on:** its texts under their names, with the service's credit line and the address of the record. Only for a service whose rules were read and allow it.
- **Which services may be passed on:** Open Archives (its page for AI agents invites them) and Wikidata (its structured data is in the public domain). WikiTree's policy pages refuse automated readers, so no tool could read them; it stays out until the project owner has read them or asked. The Library of Congress, the Internet Archive and the US National Archives stay out for now.
- **The check of a quote:** every reason an AI gives must quote the record. A quote counts when it is the whole of one text of the record, or whole words of it of at least four characters. Where the check cannot be sure it says no.
- **The check of a proposal:** a verdict, a confidence, and reasons that each quote the record. A reason whose quote is not found is dropped. A proposal with no reason left is refused, and so is a verdict that no kept reason stands behind.

Decided by the project owner the same day: the AI reads Open Archives and Wikidata at first; the user starts every session in the app, for chosen people, with a cap on requests; proposals stay in memory until the user keeps one; and there is no way to switch the masking of living people off.

A Claude Opus subagent and Codex each reviewed the change. Their findings were checked against the code and fixed:

- A date could carry free text ("INT 1881 (told by …)", or a date of a calendar the app cannot read).
- The search of the tree looked at the first 500 matches before leaving the living out, so many living people of one name could push others out of the answer.
- A quote could start or end inside a character that stands for several, so "1851" was found in "185½".
- Two different answers, "not in the tree" and "may be living", told of an id that a living person has it.
- A word at the place where a text was cut counted as a whole word, and the place of a living brother or sister in a list told about when they were born.

Turned down: the order of the matches of a search is worked out over all names of the tree, which could shift the order of the others by a little; nothing of a living person can be read from it in practice.

Not done: nothing uses these rules yet, and no AI has tried them; they were tried by tests with made-up people only. Places and names are given as the user typed them, so a remark typed into a place field would be passed on.

Tests: 1287 unit tests (1231 before) and 44 end-to-end tests.

### The results that fit a person best stand first

Commit [`40ed958`](https://github.com/speedyrulz/rulz-kinspora/commit/40ed958). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43640172541) passed: formatting, lint, type check, the unit tests, the end-to-end tests against the built app, and the installer build with the tests of the packaged app.

The results of a service stood in the order the service gave them, so a result labelled "Fits well" could stand below one that only may fit. That was seen when the search for ancestors was tried against WikiTree (the entry below), and the project owner asked for it to be changed.

- **By label:** first the results that fit well, then those that may fit, those with little to go by, and last those that do not fit.
- **Within one label** the order of the service is kept. An answer without labels, as from a service that searches texts, is left as it came.
- **In both searches:** the search for one person, and the search for a person and their direct ancestors.
- **"More results"** in the search for one person: each further page is ordered by itself and added below what is already shown.
- **A result keeps its place** when its label changes after facts were taken over from it, until the next search.

A Claude Opus subagent reviewed the change. It found nothing in the app that goes by the order of a service, and two sentences of the plan that the change made untrue; both are corrected. It also asked for a result with little to go by in the new test, which was added.

Not done: results are not ordered across the pages of "More results", the inbox is not ordered by fit, and there is no filter that hides what does not fit.

Tests: 1231 unit tests (1230 before) and 44 end-to-end tests.

### The search for ancestors, tried against WikiTree once

Commit [`301ff27`](https://github.com/speedyrulz/rulz-kinspora/commit/301ff27), a note in the plan only. The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43638648566) passed.

The entry below says the search was not tried against the services themselves. With the project owner's go-ahead it was then tried against WikiTree, once: the built app, a tree of three people of public history who died more than 150 years ago (a person and both parents), and WikiTree alone.

- **Three requests were announced and three were sent,** 1.3 and 1.2 seconds apart. Each was answered.
- **Every person had a result labelled "Fits well",** with the right dates and places. One person had four more results, labelled "May fit" and "Does not fit". One profile was counted as not shown.
- **Seen in this:** the results of a person stand in the order WikiTree gives them, so one that fits well can stand below one that may fit. The search for one person does the same.

Still not tried: Open Archives, and a service that answers "too many requests" or not at all. Those are covered by the tests only.

### A search for a person and their direct ancestors in one go (Phase 4, part 4.4)

Commit [`2362c6f`](https://github.com/speedyrulz/rulz-kinspora/commit/2362c6f). The CI run passed: formatting, lint, type check, the unit tests, the end-to-end tests against the built app, and the installer build with the tests of the packaged app. ([CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43637492561).)

One press can now search for several people: a person and their direct ancestors. The project owner decided on 2026-11-14 that one press may do so, and which services such a search asks. With this part Phase 4 is complete; the optional AI assistant (4b) is not started.

- **A button "Search for ancestors" on a person's page.** Its window first lists who would be asked for, the nearest first, with the name and the years that would be sent for each. It also lists who is left out and why: a person who may be living, one without a given name or a surname, one without a year of birth or death.
- **The user chooses how far back,** from the parents to five generations (three to begin with), and which services are asked. The window says how many requests the press sends at most, and to which service. Nothing is sent before "Start" is pressed.
- **WikiTree and Open Archives only,** and only those ticked. WikiTree is ticked to begin with. The newspapers, the books, the National Archives and Wikidata stay with the search for one person.
- **One request for each person at each ticked service,** for the first 20 results, with at least a second between two requests to one service. That is slower than either service allows.
- **Nothing is asked twice.** A request that failed is not sent again. A service that answers "too many requests", or does not answer twice in a row, is asked no more in that search. When the internet cannot be reached the search ends.
- **Each person is looked at again just before their request is sent.** If they were deleted, renamed, given other years or may now be living, nothing is sent for them, and the window says why.
- **It never starts by itself and never runs without its window.** "Stop" ends it, and so do closing its window, closing the tree, putting a backup in the tree's place, loading the page again and quitting the app. An answer that comes after the end is dropped.
- **The results stand person by person,** with the labels "Fits well", "May fit" and the others, and the buttons of a search for one person: compare, attach as a source, keep for later, not this person. A person with a result that fits is unfolded; the others are one press away.
- **Nothing is written into the tree by the search.** A result reaches the tree only by a press for that result, and each such press is one step that Undo takes back. What the search found is in memory until its window closes.
- **The notice of the record search is shown again** (version 5), because one press can now send the names and years of several people.
- **A record found for two people can be kept or attached for each.** Until now the app remembered a result by its service and key alone, so it belonged to the person it was found for last.

Two design views were asked for before building, from OpenAI Codex and a Claude Opus subagent, and both reviewed the result. Neither found a request sent before the notice or for a person who may be living, a request to a service such a search may not ask, a second request for one person at one service, or a write into the tree by the search. What they found, and what was done: when the look just before sending refused a person, the reason was lost and the window said only "not asked" (both; the reason is now kept, and a test changes a person while their request waits). Loading the page again left the search going with no window (Opus; the main process now ends it). Putting a backup in the tree's place did not end a search or clear what was found (both; restoring now tells the search, as closing does). An older answer about how the search stands could be shown after a newer one (both; the window leaves it aside). A refused start could leave the window at "Loading" (Codex). One test proved less than it said (Opus). Three findings were turned down: that a list can be started from twice, since that is what opening the window again does and the limits of each service are kept under it; that the limit of 5,000 remembered results could drop one a window still shows, since a full search brings 2,520 and its window is modal; and that a service left because the app's own count is used up is said to have asked for it, since the message in that case says otherwise.

Not done: the search was not tried against WikiTree or Open Archives themselves, and their terms were not read again for this part. Direct ancestors only: no descendants, no brothers and sisters, and no way to untick one person of the list. The first 20 results of each service only. The app does not remember who was asked for, so a second search for the same people sends the same requests again unless the answers are still in memory. There is no "keep all that fit well". The window was checked by eye in two screenshots.

Tests: 1230 unit tests (1217 before) and 44 end-to-end tests (41 before).

### A config for shipping changes

Commit [`18d55e0`](https://github.com/speedyrulz/rulz-kinspora/commit/18d55e0). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43634973808) passed: formatting, lint, type check, the unit tests, the end-to-end tests against the built app, and the installer build with the tests of the packaged app.

The repository now carries `.claude/ship.json`, which tells a Claude Code session how a change here is shipped: the checks to run before a push, the push to `main`, the CI run to watch, and the wiki pages to look at. The app does not read it, and nothing in the app changed. See [Development](Development#keeping-this-wiki-current).

### An inbox: results kept for later, and results turned down (Phase 4, part 4.3)

Commits [`c8cc644`](https://github.com/speedyrulz/rulz-kinspora/commit/c8cc644) and [`b5c0d2a`](https://github.com/speedyrulz/rulz-kinspora/commit/b5c0d2a). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43624512454) of the first failed in one new unit test: the test of the limit of 5,000 kept or turned-down results wrote its 5,000 rows one by one and took 6.1 seconds on the runner, where a test is given 5. The second commit changes that test only, to write the rows in one transaction. The run of the second passed: formatting, lint, type check, the unit tests, the end-to-end tests against the built app, and the installer build with the tests of the packaged app. ([CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43624973509).)

A result of a search can now be kept to look at later, or turned down for the person it was found for. The project owner decided on 2026-11-14 that results may be stored on disk; they are stored only when the user presses a button for one result.

- **"Keep for later" on every result.** The result is written into the tree's file for that person. A button "Inbox" in the bar at the top says how many are kept and opens the list.
- **"Not this person" on every result** ("Not about this person" for a text). A later search for that person leaves the result out and says how many it left out. "Show" lists them, and "Allow again" takes the turning-down back. For another person the same record is shown as before.
- **The inbox** lists what is kept, the latest first, for everyone or for the person whose page is open, and in a second list what was turned down. A kept result shows what the record says, the day it was read, the person it is for, and how well it fits that person as the tree has them now. It can be compared with the person, attached as a source, turned down or removed.
- **Saved in the tree's file,** so it is in the tree's backups and goes where the tree's folder goes. Each keeping, turning down and removing is one step that Undo takes back. Nothing of it is written to a GEDCOM file.
- **A kept result is the record as its source had it on the day it was kept.** Nothing is asked of a source from the inbox. A citation made from a kept result carries the day the record was read.
- **Of a result of the US National Archives only the identifier is kept,** because their terms do not allow keeping more. The app makes the record's address from the identifier.
- **What is read back from a tree's file is checked again,** since a tree's folder can come from anywhere: the shape of the record, its source and key, every text, its address, and the moment it was read. What fails the check is listed and can only be removed.
- **When two people are merged,** what was kept or turned down for the one who goes moves to the one who stays.
- **The buttons of a result now stand in a row under it,** and the bar at the top wraps onto a second row in a narrow window.
- **The notice of the record search was reworded** to say that keeping and turning down are saved in the tree's file. It is not shown again to those who agreed before, because nothing more is sent than before.

Two design views were asked for before building, from OpenAI Codex and a Claude Opus subagent, and both reviewed the result. Neither found a way for the app's page to supply what a record says, nor a request sent from the inbox. Their findings were in what is believed of a row of a tree's file, and in how the lists keep up; all but one were fixed. The line a result was shown under could name another record than the one that was cited. An address of the National Archives was believed from the file. A moment that is none could stop the inbox from being shown. A row of a crafted file could be listed and not be removable. A result that came again with a later page of a search was shown as it came first and acted on as it came last. "More results" in the inbox could land in the wrong list. A merge could lose a kept record where the person who stays had turned the same result down; it is now kept. One finding was turned down: the labels of the search window are not put right when keeping is undone, which cannot happen while that window is open. The two design views differed on whether the notice should be shown again to everyone; it is not, and the project owner can overrule that.

Not done: a kept result is not read again from its source. Nothing puts a result into the inbox but the user; a search for several people in one go is part 4.4 and needs the owner's decision. Turning down is for one person, not for the whole tree. The inbox is not sorted by fit and has no search of its own.

Tests: 1217 unit tests (1185 before) and 41 end-to-end tests (40 before).

### A result beside the person, and its facts taken over (Phase 4, part 4.2)

Commit [`549999d`](https://github.com/speedyrulz/rulz-kinspora/commit/549999d). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43618867977) passed at the second attempt. The first failed in one test, the timed import of a 10,000-person file in the packaged app: 16.5 seconds where 10 are allowed, while the same run imported the file in 4.7 seconds in the built app. The second attempt took 7.4 seconds. This change does not touch importing.

A result of a search can now be set beside the person it was found for, and what it says can be taken over into the tree.

- **"Compare" on a result that is a person or a record of one.** A window shows, for the person's birth, baptism, death and burial, the date and place the tree has, what the record says, and how the two stand: "The record is more exact", "Your tree is more exact", "They differ", "Only the record has it".
- **The user ticks what to take over.** Nothing is ticked at the start, and date and place are ticked apart. A line says what the event will read.
- **One press, one step.** The dates, the places, an event the tree did not have, and the citation of the record for the person and for each event are written together, and one Undo takes all of it back. A press that is refused writes nothing.
- **What says less is not offered:** a year where the tree has the day, a place whose parts are all in the tree's already, a shorter place that begins as the tree's does.
- **A record is read by the part the person has in it.** A baptism is not written as a birth, nor a burial as a death. Nothing is taken from a record in which the person is a bride, a groom, a parent or a witness.
- **Names and the sex are shown for reading** and are not taken over.
- **The tree must still be as it was shown.** If it changed meanwhile, the press is refused and the window shows the comparison as it stands now.
- **Nothing is sent to the internet** for any of it. The page of the app never supplies what a record says: it names the result and says what to take, and the values are those the app read from the source.
- **The labels of the list are worked out again** after facts were taken over. That closes the one finding left open in part 4.1.

Two design views were asked for before building, from OpenAI Codex and a Claude Opus subagent, and both reviewed the result. Neither found a fault in the write itself. Their findings were in how places and dates are compared, and that part was rewritten: two towns of one name were called "the same town", a shorter place could be offered over a longer one that begins alike, a record could be offered as the source of an event whose date it contradicts, a christening of the tree was not seen beside a record of a baptism, "about 12 March 1850" beside "1850" was called more exact, a long place was shown whole and written cut, and the notice said "taken over" after a press that only cited. One finding was turned down: the list is not put right when a take is undone, which cannot happen while the search window is open.

Not done: places are compared by their words, so "VT" and "Vermont" are not known to be the same, and the window then says only that two places begin alike. A cremation is not set beside a burial. A second event of a type cannot be added where the tree has one. Names, the sex and marriages are not taken over.

Tests: 1185 unit tests (1101 before) and 40 end-to-end tests (39 before).

### How well a search result fits the person (Phase 4, part 4.1)

Commit [`4e32fe4`](https://github.com/speedyrulz/rulz-kinspora/commit/4e32fe4). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43614279462) passed.

Phase 4 has started. A source answers a search with everyone of a name; the app now says which of them may be the person of the tree.

- **A label on each result that is a person or a record of one:** "Fits well", "May fit", "Little to go by", "Some details conflict" or "Does not fit", and under the name what agrees and what speaks against it. No number is shown.
- **What a result is held against** is the person as the tree has them: every name, the years of birth and death, the places, the sex. It is done on the user's PC, and nothing is sent to anyone for it. What was typed into the search form plays no part.
- **Names, as sources write them.** A title before a name and a suffix after it are set aside, and so are the small words of a surname ("van", "de"). A middle name that only begins like the surname is no surname.
- **Dates, as far as either side knows them.** "Before 1840" is not 1840: a date that is open to one side can speak against a fit and never for it. A date of the tree that spans many years agrees with any of them and counts for little.
- **A record of an event is read by the part the person has in it.** Only the record of a person's own birth or death can "fit well". A marriage or a witness's name says that someone of that name lived then.
- **Newspapers, books and archive descriptions get no label.** They are found by their words.
- **A measurement on made-up cases.** A generator makes people who do not exist, with results that are theirs and results of namesakes. Of 846 results shown as a strong fit in the second of two sets, 840 are right; the six others are two people of one name, born in one year in one town, which nothing in a record tells apart. The test fails when a strong fit is wrong although the record could have told.
- **What the measurement does not show:** how often a label is right for real records. The cases are made by the same hand as the scoring.
- **The end-to-end tests no longer take the screen.** They open the app's window beyond the edge of the screen, without focus and without a button on the taskbar. `RULZ_E2E_SHOW=1` shows it again.

Two design views were asked for before building, from OpenAI Codex and a Claude Opus subagent, and both reviewed the result. Their reviews found a dozen ways in which the first version claimed too much, and the reading of names, dates and places was rewritten: a date given as "before" a year read as that year, a wide date of the tree counted as "the same year", a reckoned end of a life worded as a known death, a middle name passing for a surname, a suffix or a title making a name another name, a neighbouring town counted as the same place, a child in a record held to be an adult, and a test that could let a wrong strong fit pass. One finding was left: a label is not worked out again if the tree changes while the search window is open, which the window does not allow.

Not done: relatives are not compared (a result carries none yet), places are compared by the town's name only, and the app does not know how common a name is. Whether one press may search for many people at once (part 4.4) is for the project owner to decide.

Tests: 1101 unit tests (1071 before) and 39 end-to-end tests.

### A second trial: the Library answers in time, and a wrong key is refused

Commit [`60f3f24`](https://github.com/speedyrulz/rulz-kinspora/commit/60f3f24). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43610654406) passed.

- **The Library of Congress answered** within the 90 seconds it is now given. With 20 it had not.
- **A key that is none was refused by the National Archives,** and the window said that the Archives did not accept the key, without a word of the key itself. Until now nobody knew how the Archives answer to a wrong key.
- **What changed.** Only notes, in the plan and in the two sources' manifests.
- **Still open.** What the Archives answer to a key that is over its monthly limit. That was not tried, and should not be.

### The National Archives search was tried, and works

Commit [`5a51b32`](https://github.com/speedyrulz/rulz-kinspora/commit/5a51b32). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43609339577) passed.

- **What was open.** The search of the US National Archives was written from their documentation, without a key, and had never been tried against the service.
- **What happened.** The project owner entered their own key in the app and searched. The Archives answered with several hundred results, each with its title and its level of description ("Item", "File unit"), and each can be attached as a source. The answer has the shape the connector was written for.
- **What changed.** Only notes: the manifest, the connector, the plan and the access checklist no longer say that the search is untried.
- **Still open.** No years stood with the results that were seen, and what the Archives answer to a wrong or used-up key is not known.

## 2026-11-13

### The Library of Congress gets 90 seconds to answer

Commit [`7fb9765`](https://github.com/speedyrulz/rulz-kinspora/commit/7fb9765). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43551603920) passed.

- **What went wrong.** When the project owner tried the search, the Library of Congress did not answer within the 20 seconds the app gives a service, and the window said "did not answer in time". A search of its newspapers can take a minute and more, above all for a common name over many years.
- **What changed.** A source's manifest can name the time the source is given (`timeoutSeconds`). The Library's is 90 seconds, and while it searches the window says that this service can take a while.
- **The trial of the National Archives.** In the same trial the owner's key was saved and three requests went out to the Archives, by the app's count. What the Archives answered is not yet confirmed.

Tests: 1071 unit tests and 39 end-to-end tests.

### The US National Archives, and a key of your own (Phase 3e)

Commit [`7c57370`](https://github.com/speedyrulz/rulz-kinspora/commit/7c57370). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43548340014) passed on its second try. On the first, the timed import of a 10,000-person file took 15 seconds in the packaged app, against its limit of 10; on the second it took 7, as in earlier runs. This part does not touch the import.

With this, Phase 3 is complete: six services are searched from a person's page, two more are opened in the browser, and every result attaches as a source with one click.

Added:

- **The catalog of the [US National Archives](https://catalog.archives.gov/)** under the form for words, now called "Newspapers, books and archives". A result is the description of something the Archives hold, with what kind of thing it is and the years it covers.
- **A field for a key of your own.** The Archives give a key out for free by email. You type it in once; Windows encrypts it for your account, and the app keeps only that. The app never shows the key again, and tells its own window only whether one is saved.
- **The key goes to the Archives with every search and nowhere else.** It tells them whose search it is; the notice says so, and is shown again before the first search.
- **A count of the month.** A key allows 10,000 searches a month. The app counts its own and stops at 9,000, and the window shows the count.

Decided while building:

- **Nothing the Archives send is stored.** Their terms ask for that. The app keeps no answer of theirs, and a description you attach is cited by its identifier and address alone.
- **The connector was written without a key and was never tried against the service.** The key is the project owner's, and no tool that builds the app may see it. The tests use a made-up key and look for it wherever it must not be.
- **A month starts when its first day has begun everywhere on Earth,** because the Archives do not say by which clock they count.
- **Only the words are sent,** not the years or the state.

Reviewed by two helpers, OpenAI Codex and a Claude Opus subagent. Neither found a way for the key to leak. Five findings were fixed, all about the count or the wording of an error: a count that could not be read started again at nought, and setting the clock forward and back gave a fresh month. Two were left with reasons. All are listed under "Phase 3e outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

Not verified: the search itself, against the real service. If the Archives answer otherwise than their guide shows, the window says that it cannot read the answer.

This product uses the National Archives Catalog API but is not endorsed or certified by the National Archives and Records Administration.

Tests: 1070 unit tests (1036 before) and 39 end-to-end tests (38 before).

### Archive records and Wikidata (Phase 3d)

Commit [`3739efa`](https://github.com/speedyrulz/rulz-kinspora/commit/3739efa). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43541858824) passed.

Added:

- **Two more services under "People".** A search for a person now asks WikiTree, Open Archives and Wikidata, and shows the results under each one's name.
- **[Open Archives](https://www.openarchieven.nl/en/)** indexes the records of Dutch and Belgian archives. A result is a record of an event that names the person in a role: the child of a birth record, the bride or a witness of a marriage. It shows the role, the event with its date and place, the kind of record and the archive that holds it.
- **[Wikidata](https://www.wikidata.org/)** has entries for people of some note. A result shows the name, a few words about the person, and the birth and death as exactly as Wikidata knows them.
- **The form says which service is sent what.** Open Archives is sent the name and a span of years from two years before the birth to two years after the death (with only one of the two years, 110 years from it). Wikidata is sent the name only. The notice is at its third wording and is shown again before anything is sent.
- **Either kind of result attaches as a source with one click,** like a WikiTree result.

Decided while building:

- **Nobody who may be living is shown.** An archive record is shown when it is the record of the person's own death, or when its event lies more than 110 years back. An entry of Wikidata is shown when it gives a death, or a birth whose latest possible year lies more than 110 years back. The window says how many results it left out.
- **Wikidata is asked in one question,** through its Query Service. The other way, two requests to the wiki's own API, was measured: five entries with all their claims came to 533 KB, against a few KB for the one question.
- **Nothing typed can be a command to either service.** For Open Archives digits are taken out of the name too, because after a name they mean years to it.

Reviewed by two helpers, OpenAI Codex and a Claude Opus subagent. Six findings were fixed, four of them on the rule for living people: the 110 years were a year too short, a birth known only to the century counted from its first year, the earlier of two births counted, and a text that only began like a date counted as a death. One was left with a reason. All are listed under "Phase 3d outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

Not verified: the terms of reuse of each archive behind Open Archives were not read; a result names its archive.

Tests: 1036 unit tests (1005 before) and 38 end-to-end tests. The five checks against the services themselves passed.

### Newspapers and books, searched for words (Phase 3c)

Commit [`7dfe391`](https://github.com/speedyrulz/rulz-kinspora/commit/7dfe391). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43527326778) passed.

Added:

- **A second form in the search window, "Newspapers and books".** It asks for words, whether they must stand together, the years of printing and a state of the United States. It starts with the person's name as a phrase, from the year of their birth to the year after their death.
- **The newspapers of the Library of Congress** ([Chronicling America](https://www.loc.gov/collections/chronicling-america/)) are searched in the text of their pages. A result is one page of a newspaper, with its date.
- **The books of the [Internet Archive](https://archive.org/)** are searched in their titles, authors and descriptions, not inside them. The Archive is sent the words only.
- **A page or a book attaches as a source with one click,** like a WikiTree result: the citation holds the title, who made it and when it was printed, the address and today's date.
- **The form says which service is sent what,** and so does the notice. The notice now has a number: whoever agreed to its earlier wording is shown it again before anything is sent.
- **A service that asks to be left alone is left alone, also after the app is closed and opened again.** The Library of Congress shuts a program out for an hour when it is asked too often. The app keeps the times it asked each service, and not what it asked.

Decided while building:

- **A result is found by its words alone.** Whether a text is about the person is for the user to read. The Library does not say where on a page the words stand, so no excerpt is shown.
- **No search inside the text of books.** The Archive documents no API for it; its website uses one it marks as beta, and the app does not.
- **Nothing typed can be a command to a service's search:** quotes, brackets and the like are taken out before the words are sent.
- **The Internet Archive's limit is the project's own,** 30 requests a minute; the Archive publishes none.

Reviewed by two helpers, OpenAI Codex and a Claude Opus subagent. Eight findings were fixed, among them "More results" asking for the same page for ever after a short page, a damaged setting that could keep a source shut for good, and a "forbidden" answer that did not pause the source. One was left with a reason. All are listed under "Phase 3c outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

Not verified: the Internet Archive's Terms of Use could not be read by the tools used; the project owner should read them.

Tests: 1005 unit tests (960 before) and 38 end-to-end tests (37 before). The three checks against the services themselves passed.

Commit [`3cd392d`](https://github.com/speedyrulz/rulz-kinspora/commit/3cd392d) put the right day on this part in the plan: it was first written as the day after.

### The timed import test runs after the other unit tests

Commit [`91a7ad8`](https://github.com/speedyrulz/rulz-kinspora/commit/91a7ad8). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43515475263) passed.

- **What went wrong.** The test that a 10,000-person file imports in under 10 seconds ran alongside every other test file. On a busy machine the import took about 11 seconds and the test failed, while alone it takes about 4.
- **What changed.** Test files with a time limit are listed under `TIMED` in `vitest.config.ts`. `pnpm test` runs them after all the others, one at a time. The limit is still 10 seconds, and the test itself is unchanged.
- **Checked:** the whole suite of 960 tests passed four times in a row on the machine where it had failed three times in a row.

The app itself is unchanged.

### The FamilySearch Family Tree connector is dropped

Commit [`cc50f86`](https://github.com/speedyrulz/rulz-kinspora/commit/cc50f86). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43510175998) passed.

- **FamilySearch answered the project's application on 2026-11-13 without access.** It limits its API to businesses and developers who build and market applications that they alone own, and does not offer it to open-source or personal projects. This project is open source and free.
- **The connector is dropped from the plan,** by the project owner's decision the same day, and its manifest is removed. The app now knows eight sources: four live, two downloadable and two link-only.
- **What stays:** the button that opens FamilySearch's record search in your own browser, and the form that cites a page you find there. The app fetches nothing from FamilySearch.
- **The project owner has a key for the US National Archives catalog** since 2026-11-13. It is kept outside the repository. Part 3e builds the search that uses it; every user of the app enters their own key.

No behaviour of the app changes with this commit, apart from the count of sources on the start screen.

### The record search, attaching results and links to other sites (Phase 3a and 3b)

Commit [`4da03b5`](https://github.com/speedyrulz/rulz-kinspora/commit/4da03b5). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43507641642) passed.

Phase 3 has started with its first two parts. The phase's test, "a search returns results grouped by source, and one click attaches a record as a citation", is met for one source.

Added, part 3a:

- **"Search records" on a person's page.** The window starts with the person's name and years of birth and death, each of which can be changed or emptied. "Search" sends them to [WikiTree](https://www.wikitree.com/). Results come twenty at a time, with a name, the birth, the death and a link that opens the profile in the browser.
- **A notice before the first search.** It says what is sent, to whom, when, and what is kept. Nothing is sent before you agree, nothing while you type, and nothing in the background.
- **No search for a person who may be living,** by the same rule as the exports. Profiles that WikiTree marks living or private are not shown.
- **One HTTP client for every source.** It asks only the address in the source's manifest, over HTTPS, without cookies and without a cache on disk, and never more often than the manifest allows.
- **A weekly check against WikiTree itself** (`pnpm test:contract`), run by its own workflow and not as part of CI.

Added, part 3b:

- **A citation has a web address and the day it was consulted.** Both are read from and written to GEDCOM files. The address Ancestry writes for a record (a `WWW` line under the citation's `DATA` line) is now shown and opens in the browser.
- **"Attach as a source" on a result.** One click cites the record for the person: the source is the site, and the citation holds the name and id of the profile, its birth and death as the site gives them, its address and today's date. One Undo takes it back. A tree keeps one source per site.
- **Links to sites the app never fetches:** [Find a Grave](https://www.findagrave.com) and the record search of [FamilySearch](https://www.familysearch.org). A button opens a search for the same four fields in your own browser. The notice says that the site and the browser's history then hold them, and the app does this for no person who may be living.
- **The clip form.** "Cite a page you found there" makes a source of a page from your browser: you paste its address, and the app keeps the address and the day. It does not fetch the page.

Decided while building:

- **The page only names a result.** To attach, the page sends the person, the source and the key of the result; the main process cites what it read from the source itself.
- **A pasted address is checked, not changed.** It must be an http or https address without a user name, spaces or characters that cannot be seen.
- **The file that builds the links has no way to fetch,** and a test checks that.
- **The tree file format is at version 9.** An earlier build cannot open a tree once this build has opened it; a copy is put in the backups folder first. Trees imported earlier get their addresses from the lines the tree kept.

Reviewed by two helpers for each part, OpenAI Codex and a Claude Opus subagent. For part 3b six findings were fixed, among them an upgrade that missed a tag written in small letters, a source that was taken for a site because it shared its title, and a date that does not exist emptying a stored date. One was left with a reason. All are listed under "Phase 3a outcome" and "Phase 3b outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

Not verified: the search addresses for Find a Grave and FamilySearch follow what is publicly written about each site and were not tried against them, because neither the app nor its build may ask these sites.

Tests: 960 unit tests (856 before) and 37 end-to-end tests (34 before).

### The life timeline and the map (Phase 2e)

Commit [`556412a`](https://github.com/speedyrulz/rulz-kinspora/commit/556412a). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43443459614) passed.

With this, Phase 2 is complete.

Added:

- **A timeline on a person's page.** "Timeline and map" tells the life in order: the person's own events, the events of the couples they are one of, and the births and deaths close to them while they lived. Each line gives the date as typed, how old the person was, the place and the relative it concerns. A tick box takes the births and deaths in the family away.
- **An age that is as sure as the dates.** Two full dates give "age 23". A date that names only a year gives "age 22 or 23", a period gives "age 20 to 45", and an open-ended date such as "before 1850" gives none.
- **Events without a date stand apart,** under "Date not known".
- **A map of the life.** Every place that is linked to the place list gets a numbered mark, and the same number stands beside the place in the timeline. Several events at one place share a mark, and a list under the map names each mark with its events.
- **Places far apart can be looked at alone.** Marks more than 700 km from each other form groups, each with its own button beside "Everything". "Zoom in" and "Zoom out" change the scale.
- **Places without a link are counted** under the map, with a pointer to "Places".

Decided while building:

- **No map tiles.** The map is drawn from outlines the app ships with: every country, and the states, provinces and counties of the United States, Canada, the Netherlands, the United Kingdom, Ireland, Australia and New Zealand, from [Natural Earth](https://www.naturalearthdata.com/), which is in the public domain. A tile server would learn which area is being looked at, and where a family lived is private. The map asks nothing of the internet, and a test checks that. This was the last open decision of Phase 2, and the project owner made it.
- **Drawn in SVG with d3-geo,** not MapLibre GL as the plan first had it. A map of a few dozen marks needs no tiles.
- **The outlines are one file of 618 KB,** built by `tools/build-map.mjs` and read when a map is first shown.
- **A relative's event counts when its date can lie within the person's life,** from the first day the birth can mean to the last day the death can mean.

Reviewed by two helpers, OpenAI Codex and a Claude Opus subagent. Nine findings were fixed, among them a birth "before 1900" that shut out what happened before 1900, a mark that enlarging the map could push out of view, and three groups of small islands missing from the outlines. Three were left as they are, with reasons. All are listed under "Phase 2e outcome" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

Tests: unit tests went from 830 to 856. End-to-end tests are still 34; the places test now also covers the timeline and the map.

Not done:

- **Roads, towns and rivers** on the map; it shows borders and coasts.
- **Borders of the time.** The outlines are today's.
- **Dragging the map,** a map of a whole tree, and printing.

### Places: suggestions, the place list and links (Phase 2d, second half)

Commit [`6cad494`](https://github.com/speedyrulz/rulz-kinspora/commit/6cad494). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43435735375) passed.

With this, part 2d is done.

Added:

- **Places offered while typing.** The place field of the event form and of the forms that add a person offers the places the tree already has, with how many events give each, and then places from a list of the world's places. The arrow keys move through them, Enter takes one, Escape puts them away.
- **A list of the world's places, downloaded when the user asks.** "Places" on the tree screen has the button. The app fetches ten files from [GeoNames](https://www.geonames.org/), about 100 MB, and builds one file of 76 MB that holds 550,187 places: every town, village, township and county of the United States, the Netherlands, the United Kingdom, Ireland, Australia and New Zealand, and the towns of 500 people and more elsewhere. The list can be downloaded again and removed. GeoNames' licence is CC BY 4.0; the credit stands in the "Places" window.
- **Finding a place.** A name is looked up by its start, without regard to case, accents and punctuation. Text after a comma narrows it to a county, a state or a country: "Springfield, Ill". A place is also found by its other names and without the words that say what it is ("Sangamon" for Sangamon County).
- **Linking a place.** A place picked from the list is linked in the same undo step as the event. "Places" lists every place of the tree, offers the entry that fits each best with a button that links it, lets another be looked for by hand, and can take a link away.
- **A linked place knows where it lies; its text does not change.** The tree keeps the entry's name and coordinates, so it does not need the list on another PC. Part 2e draws its map from this.

Changed:

- **The tree file format is at version 8.** An earlier build cannot open a tree once this build has opened it; a copy is put in the backups folder first. The upgrade adds a table and changes no row.
- **The app now asks something of the internet, for the first time:** the ten files, from one host, when the user presses the download button, and at no other time. It sends nothing about the user or the tree.
- **GEDCOM files are as before.** A link is not written to a file and not read from one.

Decided while building:

- **The link belongs to the text of the place, not to one event.** Every event with the same place shares it, and an event whose place is retyped follows its new text.
- **The download refuses what it does not expect.** The addresses are fixed. No redirect is followed. Each file has a size limit, archives are checked, a list that arrives cut short is refused, and the new list replaces the old one only when it is complete.

Two reviews, by a Claude Opus subagent and by OpenAI Codex, found no way to lose data. Nine of their findings were fixed, among them:

- A redirect could have sent a request to another host.
- Stopping the app while a new list replaced the old one lost the old one.
- Listing the places of a tree looked up fifty entries in one go and could keep the app from answering. The entries are now asked for one place at a time.
- One press could link a place to the middle of its state, when the list did not have its village. A region found only by leaving out the start of the text is no longer offered with a button.

Tried on the real export from Ancestry: its events give 260 different places; 243 are offered an entry with a button, 12 more are found by hand, and the file still exports with no line changed after every one is linked.

Tests: 830 unit tests (was 709) and 34 end-to-end tests (was 33). The tests never reach GeoNames; they answer the app's requests from sample files. The real download was done once, through the built app.

Not done:

- **The map and the timeline** (part 2e), and the decision on map tiles the map waits for.
- **Coordinates in GEDCOM files** are neither written nor read. A tree that goes out as GEDCOM and comes back has lost its links.
- **Places are linked one at a time.**
- **Only the six countries are in the list down to their villages.** They are fixed in the code.
- **Churches, cemeteries, farms and streets** are not in the list, and old names only where GeoNames gives them.
- **Texts that differ only in the case of a letter outside A to Z** ("Ö" and "ö") are two places.
- The full list is under "Phase 2d outcome: places" in [the plan](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md).

### Notes on people, events and sources (Phase 2d, first half)

Commit [`bc9dbe2`](https://github.com/speedyrulz/rulz-kinspora/commit/bc9dbe2). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43421870245) passed.

Part 2d is built in two halves. Notes came first, because the real export tried earlier today has its notes on source records, and because places wait on a download that has to be designed.

Added:

- **A note on a person, an event and a source.** A person's page has a "Note" section that shows the note with its lines as typed, and a form to add or change it. The event form and the source form each have a "Note" box, and an event's note shows under its details. A citation and a picture already had a note.
- **GEDCOM both ways.** The first `NOTE` line that holds its own text, under a person record, an event or a source record, is read as that note and written back. An untouched import still exports line for line. An edited note changes its own lines only.
- **Trees imported earlier are upgraded.** The tree file format is at version 7. The upgrade fills the notes in from the lines the tree kept, and a test compares the result with a fresh import of the same file. An earlier build cannot open a tree once this build has opened it; a copy is put in the backups folder first.
- **A merge keeps both notes.** The person who is left keeps their own note, or takes the other's when they have none. A second note from an imported file stays as a line kept as written. Two notes typed in the app are joined with an empty line between.

Found by an independent review of the change, and fixed, each with a test:

- Merging two people dropped the lines that stood under the second person's note, such as a source.
- Undo after the upgrade brought back an event or a source without its note, when it had been deleted before the upgrade. The upgrade now writes the note into the change log too.
- The upgrade skipped the notes of the events of a record that had been merged into another.

Tried on the real export from Ancestry: 85 source notes became fields, and the file still exports with no line changed.

Tests: 709 unit tests (was 681) and 33 end-to-end tests (was 32).

Not done:

- **Places,** the second half of part 2d: the place table, the download of the GeoNames place list, and suggestions while typing.
- **One note per thing.** A second note, and a note record that several things share, stay kept as written.
- A family and a name have no note field. A family's note stays kept and is shown nowhere.
- Clearing a note takes away the lines that stood under it in the file.
- Notes are not in the search.
- A note whose whole text looks like a pointer (`@X1@`) reads back as a pointer.
- The upgrade was tested on trees built by the tests, not on a file saved by the earlier build. The new fields were looked at in light colours only.

### The first real export from Ancestry, and a fix for its empty file lines

Commit [`06e40b8`](https://github.com/speedyrulz/rulz-kinspora/commit/06e40b8). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43370699884) passed.

A real export from Ancestry was tried for the first time: export version 2025.08, GEDCOM 5.5.1, 162 people, 48 families, 90 sources, 79 media records, 10,038 lines. The file is not in the repository.

Result:

- It imports in 0.3 seconds with nothing to report: 711 events, 687 citations with 1,378 links, 79 pictures and documents.
- After the fix below it exports with every line after the header the same.

Fixed:

- **Ancestry writes `1 FILE` with no value in every media record.** The export took the empty value to mean a file added in the app and wrote a path of its own making, which changed one line per record and named files that do not exist. The export now leaves the FILE line of every record that came from an imported file as written, unless the file goes along in a GEDZip file. One new unit test, in the shape of Ancestry's records (681 unit tests).

What the file showed, for later parts:

- **"Find the files in a folder" finds nothing for a tree from Ancestry,** because the file gives no file name to look for. "Choose the file" works, one picture at a time. Matching by title, or by the size and dimensions the record states, is not built.
- Ancestry's description of a picture (`_DSCR`), its date and its place are kept as written and not shown.
- The mark of a person's main picture (`_PRIM`) and its cropping (`_CROP`) are kept as written and not used.
- The tree has no note on a person, an event or a family. The only notes are on source records.
- A marriage or a divorce written under a person, not a family, is kept as written and shows as GEDCOM text.
- Some citations carry the web address of the record (`DATA` with `WWW`), which the citation form has no field for.
- Places are plain text of one to five parts separated by commas.
- The file ends its lines with a line feed alone, and 16 values have a carriage return in them, which the export does not write.

Decided by the owner:

- The GeoNames place list is downloaded by the user on first use, not shipped with the app.
- The default region priority stands: United States, then Netherlands, United Kingdom and Ireland, Australia and New Zealand.

Not done:

- One file was tried. A large real tree, a tree with living people marked private, and an export from any other program have not been.
- The end-to-end tests were not run locally before the push; the CI run covers them.

## 2026-11-12

### Pictures and documents in GEDCOM files, and GEDZip (Phase 2c)

Commit [`f31b46f`](https://github.com/speedyrulz/rulz-kinspora/commit/f31b46f). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43232823721) passed.

The pictures and documents a GEDCOM file names are now files of the tree, shown where the file attaches them. A GEDCOM file names files and does not hold them, so each one says "Not in the tree" until the tree is given the file itself. A GEDZip file holds the files too, and the app now reads and writes one.

Import:

- A GEDCOM file names a picture in one of two ways: as a media record that other lines point at, or as a description written in place under a person or an event. Both are read. Descriptions in place that say the same in the same words are one file attached several times.
- Each one becomes a file of the tree with its title and note, attached to the person, family, event, citation or source it stands under. It shows on the person's page, under its citation and in "Media", like a file added in the app.
- Until the tree has the file itself, its tile says "Not in the tree" and the viewer shows the path or web address the imported file gave. A web address is a link that opens in the browser.
- The import report counts pictures and documents and says how many of them the tree holds. Media records are no longer counted among what is kept as written.
- A person's page no longer lists media lines among the items the app has no fields for.

Giving the tree the files:

- Added "Find the files in a folder" to "Media". It looks in a folder picked in the Windows dialog, and in the folders inside it, for the missing files by name. It takes a copy of each one it finds and says how many it found. All of them are one undo step.
- When two files of one name fit equally well, neither is taken, and the app says how many such cases there were.
- Added "Choose the file" to the viewer, which does the same for one file.
- "Media" can list only the files that are not in the tree.

GEDZip:

- The import reads a `.gdz` file, or any zip file that holds exactly one GEDCOM file, and takes the pictures it names into the tree. GEDZip files were refused before.
- The export dialog has a new choice under "Pictures and documents": the GEDCOM file alone, which names the files, or a GEDZip file, which packs the GEDCOM file with every file the tree holds.

Export:

- An untouched import still exports line for line.
- **Files added in the app are now written,** as new media records with a pointer from everything they are attached to. Part 2b left them out.
- An edited title or note changes one line, or one line in each place a description stands. A file taken away from something loses its line there. A deleted file loses its record and every line that pointed at it.
- GEDCOM 7.0 has no description in place, so an export to 7.0 turns each into a record.
- **A picture attached only to people an export leaves out is left out too,** and the export says how many.

Existing trees:

- **A tree made by an earlier build is upgraded when this build opens it,** after a copy is put in its backups folder. Its media lines, which were kept as written, become files and attachments exactly as a fresh import of the same file would make them. Files attached in the app before the upgrade stay first in each list. An earlier build can no longer open the upgraded tree.
- **One file can now be two entries,** when an imported file lists the same picture in two records. Both are kept so that the file can be written back as it was. A file added in the app is still one entry.

Security:

- **The app opens no path a GEDCOM file names.** Such a path can be anything on the computer, and a file from someone else must not be able to pull a document into a tree that is later shared. Files come only from the archive the GEDCOM file came in, by a path that stays inside it, or from a file or folder picked in the Windows dialog.
- The page is served nothing for a file the tree does not hold, also when a file exists at the path the imported file names.
- **Nothing is written under a name from an archive.** The zip reader hands out bytes, and the media folder files them under the hash of their contents. An entry is not unpacked beyond 500 MB, or 256 MB for the GEDCOM file, whatever size the archive states.
- Nothing is downloaded from a web address.

Packages:

- `packages/core` gained `gedcom/media.ts`: reading a media record and a description in place into fields, and rewriting only the lines that changed.
- `packages/db` gained `gedcom/medialoader.ts`, which the import and the upgrade both use to make the rows, and `zip.ts`, a reader and writer for zip archives on the compression that comes with Node.js. No dependency was added.
- Tree schema version 6 adds the column `media.origin` and the table `gedcom_media`. The index on a file's hash is no longer unique.
- The contract between the page and the main process grew from 60 functions to 62: choosing the file for one entry, and looking in a folder.

Speed, measured on a solid-state disk with the files just written, so partly from memory:

- A GEDZip file with 100 files of 5 MB each (500 MB) is written in 0.7 seconds and imported in 1.1 seconds.
- Those 100 files are found in a folder and taken into a tree in 1.1 seconds.
- Upgrading the 10,000-person sample tree, which has 1,000 lines that point at one portrait, takes 0.4 seconds.
- The import and the export of that sample take as long as before, compared with the previous commit on the same day and machine.

Tests:

- Unit tests went from 599 to 680. End-to-end tests went from 31 to 32. The new end-to-end test imports a GEDCOM file that names three pictures, finds two of them in a folder, chooses the third by hand, exports a GEDZip file and a plain GEDCOM file, and imports the GEDZip file into a new tree with its pictures.
- Zip files written by the app were opened with Windows' own tools, and a zip file made by Windows was read. This was done by hand, once.

Not done in part 2c:

- **No real export from any program has been tried,** and here it matters most. How other programs write media was taken from the two standards and from memory of such files. A file that names its pictures in a way not thought of keeps those lines as written, which loses nothing, but shows no picture.
- **No GEDZip file made by another program was read.**
- **Archives over 4 GB, or with more than 65,534 files, are neither read nor written** (the ZIP64 format). The export stops, says so, and leaves no half-written file behind.
- **A file is found by its name only.** A picture renamed since the GEDCOM file was written is not found.
- The folder search looks at 50,000 files and 12 folders deep at most, and blocks the window while it copies.
- Only the first file of a media record that names several is the file. A cropping, a title for one use and a "main picture" mark on a media line are kept and exported, and not shown.
- Media under a note, an association, a submitter or a name stays kept as written.
- Nothing limits the total size an archive can make an import copy; only each entry is limited.
- The Backups dialog counts the files the tree only knows of as files in the media folder.
- The web address link is checked in a test but not clicked.
- The upgrade from version 5 was tested on trees built by the tests, not on a file saved by the earlier build.
- The new screens were checked by eye in light colours only, in one small window.

### Pictures and documents (Phase 2b)

Commit [`185f169`](https://github.com/speedyrulz/rulz-kinspora/commit/185f169). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43222541443) passed.

The app can now hold pictures and documents. A file is copied into the tree, attached to a person, a family, an event, a citation or a source, and a picture is viewed at full size. With part 2a this meets the test of Phase 2, "a scanned record can be attached, cited and viewed at full zoom", for a scan added in the app.

Part 2b is smaller than first planned. Reading and writing pictures in GEDCOM files, and GEDZip files, became a part of their own, 2c. Phase 2 now has five parts: sources and citations (2a), pictures and documents (2b), pictures and documents in GEDCOM files (2c), notes and places (2d), and the map and timeline (2e).

Adding and attaching:

- Adding a file copies it into a new `media` folder inside the tree folder. The file that was chosen stays where it was. The same file added twice is kept once and attached a second time.
- A file can be attached to a person, a family, an event, a citation or a source, and to several of them.
- A person's page has a new "Pictures and documents" section. It shows everything attached on the page as small pictures, each with a line saying what it belongs to. "Add pictures or documents" takes one file or many from the Windows dialog.
- Added "Files" beside every event and for a family. A citation shows its scans where it is listed for a fact and in its own form. A source has files of its own on its page.
- Added a "Media" button to the tree screen. It lists every file in the tree, the one added last first, finds one by title, description or file name, and can show only the files attached to nothing.
- Any kind of file can be added, up to 500 MB each and 100 at a time.

Viewing:

- A picture opens fitted to the window. It zooms with the buttons, the mouse wheel, the keyboard and a double-click, up to its real size and on to eight times that. Drag to move.
- The viewer holds the file's title and description, lists what the file is attached to with a "Remove" for each, and has buttons to open the file in another program, show it in its folder, and delete it from the tree.
- The app draws JPEG, PNG, GIF, WebP, BMP and AVIF itself. Other files, PDF and TIFF included, get a small preview where Windows can make one and open in the program Windows uses for them.
- **A file that could run is never opened from the app.** Only pictures, documents, sound and film are handed to another program. Anything else is kept and shown in its folder.

Undo, merging and deleting:

- Adding, attaching, removing and deleting files and editing their details are undo steps. Several files added in one go are one step.
- **Deleting a file from the tree leaves its copy on the disk,** so that Undo can bring it back. The app does not free that space yet.
- A merge moves the files of the record that goes away to the record kept. An event with a file attached is never dropped as a repeat.
- Deleting a person, event, citation or source leaves its files in the tree, attached to nothing.
- A file that has gone from the media folder is shown as missing. Adding the same file again puts it back with its title and attachments.

Existing trees, backups and exports:

- **A tree made by an earlier build is upgraded when this build opens it,** after a copy is put in its backups folder. An earlier build can no longer open the upgraded tree.
- **Backups do not hold pictures and documents.** They hold the tree's data. The Backups dialog now says so once a tree has files. To keep a tree safe, copy the whole tree folder.
- **A GEDCOM export does not mention the files added in the app yet,** and the export dialog says how many it left out. The pictures named in an imported file are still kept as written and not shown.

Security:

- The page never names a file by its path. Files are picked in the Windows dialog, and from then on a file is known by its id.
- Pictures reach the page through the app's own `rulz-media:` address. The main process answers it only from the media folder of the open tree. The content security policy allows pictures from that address and nothing else new.

Packages:

- `packages/core` gained `media.ts`: telling the kind of a file from its first bytes, where a file is stored, and the list of kinds that may be handed to another program.
- `packages/db` gained `media.ts`, the functions for the media folder and for attaching files. Tree schema version 5 adds two tables, `media` and `media_link`.
- The desktop app gained `mediafiles.ts`, which turns a `rulz-media:` address into a file of the open tree, and `media.tsx`, the screens.
- The contract between the page and the main process grew from 51 functions to 60.

Speed, measured on a solid-state disk with the files just written, so partly from memory:

- 40 files of 5 MB each are taken into a tree in 0.33 seconds, and one 200 MB file in 0.22 seconds.
- A person's page with 41 files is read in 0.3 ms.
- The 10,000-person import in the app took 3.4 to 3.6 seconds in three runs, as before, and 4.5 seconds in a fourth.

Tests:

- Unit tests went from 552 to 599. End-to-end tests went from 28 to 31. The new end-to-end tests attach a scan to a citation and view it at full size, add, remove, delete and bring back the files of a person, and delete a file from the tree folder and add it again, all in the real window.
- Test pictures are generated by the tests. No picture file is in the repository.

Not done in part 2b:

- **Pictures and documents in GEDCOM files, and GEDZip files.** That is part 2c.
- **Disk space is never freed,** and backups do not include the media folder.
- A file already in the tree can be attached to something else only by choosing the same file again. Files cannot be dragged into the window or pasted.
- No picture stands for a person, the order of files cannot be changed, and a face or one entry on a page cannot be marked.
- PDF, TIFF, HEIC, sound and film are not shown in the app. A very large picture is drawn whole and may be slow; the largest tried was 2,400 by 3,200.
- **The small pictures depend on Windows** and were checked on one PC only. Where Windows returns none, lists fall back to the full files and get slow.
- Copying a file blocks the window while it runs.
- The upgrade was tested on a tree built by the tests, not on a file saved by the earlier build.
- The new screens were checked by eye in light colours and in one small window only.
- **Real photographs and scans were not tried.** The test pictures are generated patterns.
- **Still no real export from Ancestry or any other program has been tried.**

The full list is under [Phase 2b outcome](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#phase-2b-outcome) in the plan.

### Sources and citations (Phase 2a)

Commit [`db06a5c`](https://github.com/speedyrulz/rulz-kinspora/commit/db06a5c). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43214447753) passed.

The app can now record where the information in a tree comes from, and say which names and events each source supports. Phase 2 is split into four parts: sources and citations (2a), pictures and documents (2b), notes and places (2c), and the map and timeline (2d). This is part 2a.

Sources:

- Added a "Sources" button to the tree screen. It lists every source with how often it is cited, and finds one by title or author.
- A source has a title, an author, where it was published or is kept, a short title and its own text. It can be added before anything cites it, edited and deleted.
- Deleting a source deletes its citations. The app says how many there are before it does so, and Undo brings them back.
- A source's page lists its citations with the facts they support and the people concerned. A click on a name opens that person.

Citations:

- A citation is one place in a source: where (a page, a sheet, an entry), what it says there, how far it can be trusted, and a note.
- Added "Sources" beside every name and event on a person's page, and for a family and for a person as a whole. It lists the citations that fact rests on, and adds, edits and removes them.
- A citation is added with a source already in the tree or with a new source made in the same step.
- One citation can support several facts. Where a source is already cited on the person's page, the form offers to use that citation again. An edit then changes it for every fact it supports, and the edit form says so.
- A person's page has a new "Sources" section. It lists each citation once with everything it supports, for example "Name, Birth, Residence".
- A citation is deleted when the last fact it supports is deleted or stops citing it. Undo brings it back.

GEDCOM:

- Source records and the lines that cite them are read into these screens and written back. The import report counts sources and citations.
- Ancestry writes a citation out again under every fact it supports. Lines that cite the same source in exactly the same words become one citation.
- An untouched import still exports line for line. An edited citation changes one line in each place it stands. A citation used for another fact is written there with the lines its first copy had. A new source gets the first free number of the form `S1`.
- Some source lines stay kept as written: a source described in place with no record of its own, a line that points at no record of the file, and citations under notes.

Existing trees:

- **A tree imported by an earlier build is upgraded when this build opens it.** Its sources, which were kept as lines of text, become sources and citations exactly as a fresh import of the same file would make them.
- **A copy of the tree is put in its backups folder first.** This is new. An earlier build can no longer open a tree once it is upgraded, but it can open that copy.

Merging and deleting:

- A merge moves the citations of the record that goes away to the record kept. A name or event with a citation is never dropped as a repeat.
- Deleting a person, family, event or name removes its citations, and Undo brings them back.

Packages:

- `packages/core` gained the reading and rewriting of source records and citation lines (`gedcom/sources.ts`).
- `packages/db` gained the functions for sources and citations (`sources.ts`) and the code that turns citation lines into rows (`gedcom/citations.ts`). Tree schema version 4 adds three tables: `source`, `citation` and `citation_link`.
- The contract between the page and the main process grew from 41 functions to 51.

Speed, measured on the 10,000-person sample tree, which has 20 sources and 10,000 citations that support 20,000 facts:

- A person's page with its citations is read in 0.3 ms, and the list of sources in 0.5 ms.
- Upgrading the tree from the earlier format takes about 1.1 seconds.
- The import is slower than before. Writing the sample to the database takes about 3.2 seconds, against 2.4 seconds without its sources. In the app the whole import took 3.2 to 3.6 seconds in three runs.

Tests:

- Unit tests went from 488 to 552. End-to-end tests went from 25 to 28. The new end-to-end tests cite a fact and use the citation again, list, edit and delete a source, and import a file with sources, change one and export it, all in the real window.
- A unit test imports a file the old way into a tree of the earlier format, upgrades it, and compares the result with a fresh import of the same file.
- The 10,000-person GEDCOM test, which stopped without a reason twice in earlier parts, did not do so during this work.

Not done in part 2a:

- **No repositories.** Where a source is kept (an archive, a library, a website) has no screen. The lines of a file that say so are kept as written and exported.
- **No web address or date consulted on a citation.** Both arrive with Phase 3.
- A citation cannot be moved to another source, and two sources cannot be merged.
- A citation can be used again only from the same person's page. The same household entry for a brother has to be typed again.
- What a citation carries beyond its four fields, such as Ancestry's record number or a link to a picture, is kept and exported but not shown.
- **The upgrade was tested on trees of the earlier format built by the tests,** not on a tree file saved by the earlier build itself. The two should be identical, but no such file was kept to prove it.
- The new screens were checked by eye in light colours and at one window size only.
- **Still no real export from Ancestry or any other program has been tried.** Programs differ most in how they write sources, so this matters more than it did.

The full list is under [Phase 2a outcome](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#phase-2a-outcome) in the plan.

### Charts, relationships, duplicates and merge (Phase 1d)

Commit [`5ad5b55`](https://github.com/speedyrulz/rulz-kinspora/commit/5ad5b55). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43206348517) passed.

The app can now draw a family tree as a chart, say how two people are related, and find and merge people who were entered twice. This completes the four parts of Phase 1. The phase stays open until the GEDCOM import has been tried on a real export from Ancestry.

Charts:

- Added a "Chart" button to a person's page. It draws their ancestors (a pedigree), their descendants, both (an hourglass), or a fan of ancestors.
- Each chart has a choice of 2 to 8 generations (7 for the fan), zoom, "Fit", and dragging to move.
- Clicking a person puts them at the centre. Clicking the person at the centre opens their details. A box shows "more…" where the tree goes on beyond the chart.
- A person with two sets of parents is drawn with their birth parents. An unknown parent leaves an empty place. The children of each partnership hang from that partner on a line of their own.

Relationships:

- Added a "Relationship" button to a person's page. It asks for a second person and says how the two are related, for example "second cousin once removed", "3rd great-grandmother" or "half-sister".
- It lists the people in between and the ancestors the two share, and says when they are related in more than one way.
- It also names partners, and relatives through one partnership, such as "father-in-law", "stepson" and "wife of an uncle".

Duplicates and merge:

- Added a "Duplicates" button to the tree screen. It compares everyone in the tree and lists the pairs most likely to be one person, each with a score from 50 to 100 and the reasons.
- Added a "Merge" button to a person's page. From there or from the list, two records are shown side by side and the user chooses which to keep.
- A merge moves names, events and family links to the record kept and drops only exact repeats. Where the two records disagree, both versions are kept and the user deletes the wrong one. A merge is one undo step.
- A person cannot be merged with their own ancestor, descendant or partner.
- A pair can be marked as different people and is then not offered again.
- Nothing is merged automatically.

GEDCOM export:

- After a merge, the record kept is written with the kept lines of the record merged into it. Lines that pointed at the merged record point at the record kept. Undoing the merge gives the original file back.
- Fixed: an export no longer writes a line that points at a person or family deleted since the import.

Packages:

- `packages/core` gained chart layout (`chart.ts`), relationship names (`kinship.ts`) and duplicate scoring (`match.ts`). No chart library was added.
- `packages/db` gained the reading of chart data, the relationship search, the duplicate scan and the merge. Tree schema version 3 adds two tables, `not_duplicate` and `merged_record`.
- **Existing trees are upgraded when this build opens them.** An earlier build can then no longer open them.
- The contract between the page and the main process grew from 36 functions to 41.

Speed, measured on the 10,000-person sample tree:

- The people for a chart are read in about 1 ms for an ordinary family. A relationship is found in under 1 ms. A merge takes 6 ms.
- The duplicate scan takes about 2 seconds and stops at its limit of four million comparisons. The window does not respond while it runs.

Tests:

- Unit tests went from 385 to 488. End-to-end tests went from 22 to 25. The new end-to-end tests draw all four charts, ask for relationships, and find, merge, undo and dismiss a duplicate in the real window.
- In one of about twelve full runs of the unit tests during this work, the 10,000-person GEDCOM test stopped before reporting its results. The same happened once in part 1c. Eight further runs in a row passed, and the cause is still unknown.

Not done in part 1d:

- The duplicate scores were set by hand and have not been checked against a real tree.
- Some duplicates are not found, for example a woman entered once under her maiden name and once under her married name.
- A file still cannot be imported into a tree that already has people in it.
- Relationships through more than one partnership are not found, and step-brothers and step-sisters are reported as unrelated.
- Charts cannot be printed or saved.
- The charts were checked by eye in light colours and at one window size only.

The full list is under [Phase 1d outcome](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#phase-1d-outcome) in the plan.

## 2026-11-11

### GEDCOM import and export (Phase 1c)

Commit [`f6c0647`](https://github.com/speedyrulz/rulz-kinspora/commit/f6c0647). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43150870878) passed.

The app can now bring in a family tree from Ancestry or another program as a GEDCOM file, and write a tree out as one. GEDCOM is the file format family tree programs use to pass a tree to one another. Versions 5.5.1 and 7.0 are read and written.

Import:

- Added a third card to the start screen, "Bring in a tree from another program". It reads a file into a new tree and opens it. The file itself is not changed.
- Files in UTF-8, UTF-16, ANSEL, Windows-1252 and the old IBM PC character set are read. The app checks the bytes and does not only trust the header.
- People, names, sex, events, families and child links go into the tree. This includes Ancestry's own `_FREL` and `_MREL` lines, which say how a child is linked to each parent.
- Everything else is kept exactly as written: sources, notes, media and other programs' own tags. A person's page lists the lines kept for that person.
- A line that breaks the format's rules is read as well as possible and listed by line number in a report shown after the import.

Export:

- Added an Export button to the tree screen, with a choice of GEDCOM 5.5.1 or 7.0. The file is written in UTF-8.
- A tree exported in the version it was imported in comes out the same, line for line, apart from the header. After an edit, only the edited lines differ.
- People who may be living are left out unless the user chooses to include everyone. A person counts as possibly living unless they are marked deceased, have a death or burial recorded, or took part in an event more than 110 years ago.
- Dates typed in the app are written in GEDCOM's own form. For example, "about 1850" becomes `ABT 1850`.
- A tree can be exported in the other version. The app converts what it has screens for, applies a set of rewrites to the kept lines, and reports how many items it wrote unconverted.

Packages:

- `packages/core` gained a GEDCOM reader and writer, the character-set decoding and the rewrite between versions, in `packages/core/src/gedcom`.
- `packages/db` gained the import, the export and the living rule. Tree schema version 2 adds a table, `gedcom_record`, that holds the lines kept from a file.
- **Existing trees are upgraded when this build opens them.** An earlier build can then no longer open them.
- An import writes through `Tree.load`, which is not recorded for undo and is allowed only into an empty tree. An import therefore cannot be undone.
- The contract between the page and the main process grew from 33 functions to 36.

Speed:

- Every database connection now keeps its temporary data in memory. Before this, SQLite created a temporary file for each write to a tree, which made an import onto disk three times slower.
- `newId()` now draws its random bytes from a pool and is fourteen times faster.
- A file of 10,000 people and 261,000 lines imports in about 3 seconds and exports in under 1 second. The target was 10 seconds.

Tests:

- Unit tests went from 206 to 385. End-to-end tests went from 17 to 22. They include importing the 10,000-person file through the real window, exporting it and comparing every line.
- The end-to-end tests replace the Windows open and save dialogs with stand-ins, so the real dialogs are not covered by a test.

Not done in part 1c:

- The import has not been tried on a real export from Ancestry or any other program. The test files were written to look like Ancestry's exports.
- A file cannot be merged into a tree that already has people in it.
- Sources, notes and media have no screens yet.
- GEDZip files (`.gdz`) are refused, with a message to unzip them first.
- The window does not respond while an import runs.

The full list is under [Phase 1c outcome](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#phase-1c-outcome) in the plan.

### Tree screens (Phase 1b)

Commit [`50c8a6b`](https://github.com/speedyrulz/rulz-kinspora/commit/50c8a6b). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43142681710) passed.

The app can now be used to build a family tree. Before this change the window only showed a system check.

Screens, in `apps/desktop/src/renderer`:

- Added a start screen: create a tree by name, open a tree folder, or reopen one from a list of recent trees. The tree that was open when the app quit reopens at the next start.
- Added a tree screen: a list of everyone by surname, a search box that finds people by any of their names, and a page for one person.
- The person page shows and edits sex, living or deceased, names, events, parents, brothers and sisters, partners and children. Relatives are links to their own pages.
- The form for adding a person shows how each date was read before it is saved. A relative can be a new person or someone already in the tree.
- Added undo and redo buttons that name the step, plus Ctrl+Z and Ctrl+Y. An edit that touches several records, such as "Add father", is one step.

Backups:

- A tree is backed up when it is closed and when the app quits, if it changed since the last backup. A backup can also be made on request.
- Backups go into a `backups` folder inside the tree folder. Each one is checked before it is kept.
- The app keeps the ten newest backups, plus the last one of each month for six months.
- A backup can be restored from a dialog. The app backs up the present state first, so a restore can be reversed.

Main process, in `apps/desktop/src/main` and `apps/desktop/src/shared`:

- The contract between the page and the main process grew from 1 function to 33. Each function checks its arguments before anything runs.
- The page can create a tree only in the default folder or a folder the user picked, and open only a recent tree or a folder the user picked.
- Added `app.db` tables for settings and the recent-tree list. A damaged `app.db` is now set aside and recreated instead of stopping the app from starting.

Packages:

- `packages/db` gained tree creation with safe folder names, backup and restore, relationship edits that count as one undo step, and the query behind the person page.
- **Behaviour change from part 1a:** deleting or unlinking a person now also removes a family left with one person and no events of its own. Part 1a removed only a family with nobody in it.
- `packages/core` gained functions that describe a date in words and format a life span such as "1850–1921".

Tests:

- Unit tests went from 103 to 206 and now cover the main process. End-to-end tests went from 8 to 17.
- The end-to-end tests cannot drive the Windows folder picker, so they replace it with a stand-in. The real picker is not covered by a test.

Not done in part 1b: a tree cannot be renamed, moved or deleted inside the app; there are no charts yet; GEDCOM import and export is part 1c. The full list is under [Phase 1b outcome](https://github.com/speedyrulz/rulz-kinspora/blob/main/docs/PLAN.md#phase-1b-outcome) in the plan.

Wiki pages updated with this change: [Home](Home), [Roadmap](Roadmap), [Architecture](Architecture) and [Development](Development).

### Tree database layer (Phase 1a) and the AI assistant plan

Commit [`b7eef42`](https://github.com/speedyrulz/rulz-kinspora/commit/b7eef42). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43135989232) passed.

Tree database layer, in `packages/db` and `packages/core`:

- Added a migration runner and schema version 1: people, names, families, children, events, a change log and a search index.
- Added typed functions to create, edit, delete and list people, names, families and events. A person cannot be made their own ancestor.
- Added undo and redo. Database triggers record every changed row, and they reject a write to a tree table made outside `Tree.transact`.
- Added search of your own tree by name, ignoring case and accents.
- Added `parseDate()`, which reads GEDCOM 5.5.1 and 7.0 dates and common English forms, and stores the typed text plus a day-number range.
- Changed `newId()` to count within a millisecond, so ids sort in the order they were made.
- The app's system check now builds a tree in memory at start-up and adds, finds, undoes and redoes a person. The window shows "Family tree engine: Ready (schema version 1)".
- Unit tests went from 21 to 103 and end-to-end tests from 7 to 8. One test loads 10,000 people and fails if writes get slower as the tree grows.
- The app window still cannot create or edit a tree. That is part 1b.

Plan:

- Added an optional AI assistant as Phase 4b: Claude plans searches and proposes record matches, and the user confirms or rejects each one. It is off by default.
- Anthropic does not allow an app to offer its own Claude sign-in, so the plan connects in other ways. Decided build order: a connector for the user's own Claude app first, then the user's own API key. Starting the user's own Claude Code from this app is built only if Anthropic confirms it is permitted.
- Added the project owner's tasks for this feature to `docs/ACCESS.md`.

Wiki pages updated with this change: [Home](Home), [Roadmap](Roadmap), [Architecture](Architecture), [Data Sources](Data-Sources) and [Development](Development).

### Wiki reminder hook and project records

Commit [`48f53b5`](https://github.com/speedyrulz/rulz-kinspora/commit/48f53b5). The [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43129878475) passed.

- Added a Claude Code hook, `.claude/hooks/wiki-reminder.cjs`, wired up in `.claude/settings.json`. After a Claude Code session pushes or merges the main repository, the hook reminds it to update this wiki. See [Development](Development#keeping-this-wiki-current).
- Linked this wiki from the README.
- Recorded in `docs/ACCESS.md` and `docs/PLAN.md` that the FamilySearch application was submitted, that the repository is public under the MIT license, and that CI runs on every push to `main`.
- No change to the app itself.

Wiki pages updated with this change: [Development](Development) (how the wiki is kept current) and [Architecture](Architecture) (the `.claude` folder in the repository layout).

### Project foundations (Phase 0)

Commit [`ee72723`](https://github.com/speedyrulz/rulz-kinspora/commit/ee72723). First commit; the first [CI run](https://github.com/speedyrulz/rulz-kinspora/actions/runs/43124323882) passed.

- Set up a pnpm monorepo: the Electron desktop app plus the `core`, `db` and `connectors` packages.
- Added the Electron shell: a sandboxed window with context isolation, a strict content security policy and a typed contract between the window and the main process.
- Added SQLite through `better-sqlite3`, with write-ahead logging, enforced foreign keys and FTS5 full-text search.
- Added UUIDv7 record ids.
- Added validated manifests for eight data sources: WikiTree, Library of Congress, US National Archives Catalog, Open Archives, FamilySearch, the 1950 and 1940 US censuses, and Find a Grave.
- Added 21 unit tests and 7 end-to-end tests. The end-to-end tests run against both the production build and the packaged app.
- Added an NSIS installer build and a CI workflow for Windows.
- Added the project plan and the access checklist under `docs/`.

### Project notes

- The repository was created and made public under the MIT license.
- The FamilySearch developer application was submitted. It is awaiting a response.
- This wiki was created.
