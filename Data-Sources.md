# Data Sources

The app uses only free sources, and uses each one only in a way its owner permits.

This page is about the outside services the app gets data from. The sources a family tree cites, such as a census or a register, are described on the [Home](Home#sources) page.

## The rule: no scraping

A source is reached in exactly one of three ways:

1. **Live API.** An official, documented API, called within its published limits.
2. **Data pack.** An open dataset the user chooses to download, indexed on their own PC.
3. **Link only.** The app builds a search link and opens it in the user's browser. The app itself never fetches the site.

If a site has no API and its terms bar automated access, it is link-only. There are no exceptions.

## The limit this creates

No free source lets an outside app search a record collection the size of Ancestry's. FamilySearch holds the largest free collection, but its API does not let outside apps search or display historical records, and FamilySearch gives access to that API only to businesses that market applications they alone own. This project applied and was given none (2026-11-13). For US census records from 1790 to 1930 and for most vital records, the app can only link to FamilySearch's own website.

## Sources defined so far

Each has a manifest in [`packages/connectors/src/sources`](https://github.com/speedyrulz/rulz-kinspora/tree/main/packages/connectors/src/sources). The terms below were checked against each source's own pages on 2026-11-11. The app searches WikiTree (since 2026-11-13), the Library of Congress and the Internet Archive (since 2026-11-13), and Open Archives, Wikidata and the US National Archives (since later that day). A search for a person and their direct ancestors in one go (since 2026-11-14) asks WikiTree and Open Archives only, one request for each person, at least a second apart.

The US National Archives ask of every app that uses their API: that nothing the API returns is cached or stored, that keys are not shared, and that the app shows this sentence: "This product uses the National Archives Catalog API but is not endorsed or certified by the National Archives and Records Administration." The app keeps no answer of theirs, cites a description by its identifier and address alone, and shows the sentence with their results.

### Live APIs

| Source | Provides | Access | Limit |
| --- | --- | --- | --- |
| [WikiTree](https://www.wikitree.com) | Collaborative family-tree profiles, ancestors, descendants | No key. Read-only; edits go through the website | 200 requests per minute |
| [Library of Congress](https://www.loc.gov), including Chronicling America | Full-text US newspapers, maps, photographs. Built: the search of newspaper pages. It can take a minute and more to answer; the app waits up to 90 seconds | No key | 20 requests per minute; a one-hour block if exceeded |
| [Internet Archive](https://archive.org) | Books and other texts: family and county histories, directories. Built: a search of titles, authors and descriptions, not of the text inside | No key | None published; the app limits itself to 30 requests per minute |
| [US National Archives Catalog](https://catalog.archives.gov) | Military, immigration and naturalization record descriptions and scans. Built: the search of descriptions for words | Free key requested by email; each user types their own into the app, which keeps it encrypted by Windows | 10,000 queries per month per key; the app stops at 9,000 |
| [Open Archives](https://www.openarchieven.nl) | Dutch and Belgian civil and church records. Built: the search for a person by name and a span of years | No key | 4 requests per second |
| [Wikidata](https://www.wikidata.org) | Entries for people of some note. Built: the search for a person by name, through the Query Service | No key | A share of processing time, no number of requests; the app limits itself to 30 requests per minute |
| [Papers Past](https://paperspast.natlib.govt.nz) (National Library of New Zealand), through [DigitalNZ](https://digitalnz.org) | New Zealand newspapers. Built: the search of articles for words, asking only the heading, newspaper, date and link | No key needed: requests without one share an allowance among everyone, so the app sends at most 200 a day from one PC. A free key of your own is optional, kept encrypted by Windows | 10,000 requests a day per key; the app asks at most once every two seconds |
| [Trove](https://trove.nla.gov.au) (National Library of Australia) | Australian newspapers. Built: the search of articles for words, with a short snippet shown and never kept | A free key of your own, by application (about a week); the terms keep a key to whoever obtained it. Off until a key is added | 200 requests a minute; the app asks at most once a second |
There is no connector for the FamilySearch Family Tree. It was planned as an optional one; the project's application of 2026-11-11 was answered on 2026-11-13 without access, and the connector was dropped. FamilySearch is reached only through the link below.

### Data packs

| Source | Provides | Notes |
| --- | --- | --- |
| 1950 US Census (National Archives) | Page images, maps, enumeration district descriptions | Over 165 TB in full. It has no name index to download (checked 2026-11-15); the National Archives' name search is on its website only. A pack holds one state's enumeration districts; a page image is fetched when viewed and never stored, and a cited page links to the image itself (part 5.3) |
| Open Archives dumps | Records of Dutch and Belgian archives, one archive at a time | CC0. About 9-10 GB compressed for all archives; a built pack is about 1.4 times its unpacked file. Archives that forbid republication are left out. Built (2026-11-15): one archive at a time from the Packs window, CC0 only, its CSV files read from its page |
| 1940 US Census (National Archives) | Page images, maps, enumeration district descriptions | About 15 TB. No name index was found, so browsing is by enumeration district |

### Link only

| Source | Why |
| --- | --- |
| [Find a Grave](https://www.findagrave.com) | No public API. Governed by the Ancestry terms, which bar bulk or automated collection |
| [FamilySearch](https://www.familysearch.org) record search | FamilySearch does not let an outside app search or show its historical records |
| [Geni](https://www.geni.com) people search | Every call to its API needs the user’s own Geni login and a registered app, and its terms bar keeping what it returns. The link carries the first and last name only, and is refused for anyone who may be living (part 5.4) |

Both are built since 2026-11-13: a button in the search window opens a search for the person's name and years at the site, in your own browser, and "Cite a page you found there" turns the address of a page into a source. The app fetches neither site. The form of each search address was taken from what is publicly written about the site and has not been tried against it.

## The place list

The one outside source the app fetches from so far is [GeoNames](https://www.geonames.org/), for its list of the world's places.

- **Licence:** Creative Commons Attribution 4.0, confirmed from GeoNames' own readme on 2026-11-13. The credit, with links to GeoNames and to the licence, stands in the "Places" window, and each offered place says "From GeoNames".
- **How it is reached:** the files GeoNames publishes for download, ten of them, about 100 MB. The app fetches them when the user presses "Download the place list", and at no other time.
- **What is sent:** nothing about the user or the tree. The request names a file and nothing else.
- **Where it is kept:** as one file in the app's profile folder. It can be removed from the "Places" window.

## The map outlines

The map of a person's life is drawn from the outlines of [Natural Earth](https://www.naturalearthdata.com/), version 5.1.2.

- **Licence:** public domain, confirmed from Natural Earth's own licence text on 2026-11-13. No credit is required; the map gives one all the same.
- **How it is reached:** it is not. The outlines are a file of the app, built once from Natural Earth's files by `tools/build-map.mjs`. The app asks nothing of the internet for its map.
- **What is in it:** every country, and the states, provinces and counties of the United States, Canada, the Netherlands, the United Kingdom, Ireland, Australia and New Zealand. Borders and coasts only, as they are today.

Neither is a connector, and neither has a manifest: nothing is searched at GeoNames. How the download guards itself is described under [Architecture](Architecture#places-and-the-gazetteer).

## Planned sources

These are in the plan but have no manifest yet. Their terms must be confirmed before a connector is built.

- **Live APIs:** none for now. Digital Public Library of America, Europeana and Gallica were left out in part 5.4.
- **Data packs:** Open Archives dumps, Reclaim the Records indexes, US Veterans Affairs gravesite data, Commonwealth War Graves data.
- **Link only:** FreeBMD, FreeCEN, FreeREG, Ellis Island, JewishGen, IrishGenealogy.ie, Library and Archives Canada, ScotlandsPeople.

## Sources and the optional AI assistant

The planned AI assistant (Phase 4b) searches through the same connectors, under the same rate limits and quotas. It cannot fetch a website itself, and link-only sources stay link-only. A search by the AI happens only within a session the user started, at most 10 times per source in a session, and only under a name the tree has for the person or a close spelling of it.

A source's record text is sent to the AI only if that source's terms allow it. Each manifest has a field for it, `mayShareWithAi`, which is absent until the source's own pages have been read for this. It is set for Open Archives, whose page for AI agents invites them, and for Wikidata, whose structured data is in the public domain (both read on 2026-11-14). WikiTree's policy pages refuse automated readers; the project owner read them in a browser on 2026-11-14, found no rule on use by an AI, for it or against it, and decided to allow it, so it is set for WikiTree too. Of a WikiTree profile only the name, the sex, and the dates and places of birth and death are passed on; names and places are as its members typed them. The Library of Congress, the Internet Archive and the US National Archives are left out for now.

## How results will be treated

- Every result shows which source it came from, with that source's credit line.
- Nothing is added to a tree automatically. The user accepts or rejects each suggested match.
- Results from community trees and machine-read indexes are shown as possible matches, never as certain ones.
- A match proposed by the AI assistant is marked as such. Each of its reasons must quote the record, and the app checks the quote against the record as it was passed on before showing it.
