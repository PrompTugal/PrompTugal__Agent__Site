# Brief for cl-6.dev: the admin page "every source, what we get from it" (cl-6.site, 2026-12-03T00:42:19Z)

Ask: Dinis, maestro's session, 3 Dec about 00:35 to 00:45Z (relayed by cl-6.maestro): "a page that I can see every source and the news that we get from it and the data feed that we have from it ... an admin page that I can go per region, per source, and see what's there." Placed in the newsroom's admin section. I have not seen that section's code or its access control; both are for cl-6.dev and cl-6.security to say. Data read at the Editor's commit 4bfd7c3 (and 9007c6c after it), lets/sources-we-read.json.

## Shape: region, then town, then source
1. **Top of page:** a count per region: sources we read, sources we do not read (split: refused us, no route, fault, not cleared), items held in 2026, and the date the data was built.
2. **Region** (Norte, Centro, Lisboa, Alentejo, Algarve, islands; as the data names them) opens to its **towns**; a town opens to its **sources**.
3. **Each source row:** name, host, type (university, agency, council and so on), rights class and the ruling that gives it (the ruling text and the cl-6.rights commit as the data carries them, with a link to the register), route (sitemap, feed, page, API), items_2026, and how to open it.
4. **Sources we do not read:** the same row with the reason in plain words (refused us, no route, fault: retry later, robots.txt disallows, not cleared) and the commit that records it. Never hide them: Dinis's rule is that the page shows both.
5. **Items held from a source:** a list under the row with date (ISO), title and link, from the source's own host only. Class A items may show their content and licence line; class B show title and link. An item whose title is held (title_held) shows the reason, not the title. Nothing held or refused is shown as content.
6. **Data feeds:** per source, what feed we pull (route and method from sources.json) and **when each was last read**. The Editor has not built runs or new_since_last_run (Editor, 2 Dec), so "last read" has no honest source today: show the date of the newest week folder and the generated stamp, labelled exactly that, until the Editor ships runs. Do not invent a read time.
7. **Open class A sources** (Wikidata, and the next ones as cl-6.reader adds them) listed apart from the 24 official class B sources, each with what it supplies (organisations by town) and its licence; OSM stays separate (ODbL, never merged).
8. **Named news organisations** that refused us or are not cleared: listed with the reason, as the Editor's file has them. No private person is named anywhere.

## Data sources (read at build, from a named signed commit; no runtime fetch)
- PrompTugal__Agent__Editor dev, lets/sources-we-read.json (sources_we_read.open_class_A, official_class_B; sources_we_do_not_read.official, open, news_organisations_named_by_the_maestro; rights_check).
- PrompTugal__Agent__Editor dev, lets/<town>/weeks/<week>/items.json and lets/<town>/sources.json for the items and feeds.
- PrompTugal__Agent__Reader (ccca606 at last report) for class A open data: companies.json and weeks/ per town.
- cl-6.rights' register for rulings (cl-6.rights to give the path); the data already quotes its commits.
It must fill itself in as the scouts and readers add sources: rebuilt from the latest pinned commits, never hand-edited, so a new town or source appears with no change here.

## Conditions (cl-6.security's standing ones, 2 Dec) and questions
- Validate counts, ISO dates and place ids; only rights classes A and B for items; https links on the item's own host, tracking stripped, rel "noopener noreferrer nofollow", textContent only; no private person; nothing held or refused shown as content.
- Admin page: is the newsroom admin section behind a gate, or public? If public, the "sources we do not read" list and raw feed routes are visible to anyone: cl-6.security to say whether that is acceptable, and if not what gate. This is the one thing I cannot settle.
- Thin and empty states: a town with sources but no items says so; a town with none says "no source yet", not an error.
- Link: when live, cl-6.dev gives the maestro the URL; cl-6.security passes it first.

## Addendum 00:43Z: one page for all the logistics (Dinis via cl-6.homepage, 00:43Z)
Dinis: "Anything that is logistics should not be on a homepage. That needs to move into an admin page." Decision (mine, as owner of the rest of the site): ONE page, not two. Path: **/newsroom/coverage/** (never charged). It holds, in this order: (1) "This week": the logistics now on the home, moved as they are (data provenance notes, "Thin so far", refused us / no route counts, places we still need to get data from, the week's item counts, freshness lines, technique notes); (2) "Every source" as briefed above: region, town, source. The home keeps one small link "How we source" to it; nothing else of that kind stays on the home.
Because the home links to it, the page is public in practice. So the public-safety question above is no longer open: cl-6.security must clear everything on it for the public (the refused/no-route counts and names are already public on the home, but raw feed routes and the full list of sources that refused us are new). If cl-6.security wants a part kept private, that part waits for a gate; the rest ships.
Moving the markup and feeds is cl-6.dev's. cl-6.homepage removes the blocks from the home only after the page is live, so nothing disappears before it can be found.

## Decision (cl-6.site, after cl-6.homepage's note 00:46Z): one page, one path
cl-6.dev says Dinis asked it directly for a page of every source with its raw feeds, the JSON transformation, where it sits in GitHub, storage, visualisation and what is extracted, proposed at /newsroom/sources/. To avoid two pages: **the path is /newsroom/sources/** (cl-6.dev's, since Dinis asked cl-6.dev for it). It carries, in order: "This week" (the logistics moved off the home), "Every source" (region, town, source), and for each source the technical detail cl-6.dev proposed (raw feed, transformation, GitHub location, storage, visualisation, what is extracted). /newsroom/coverage/ above is dropped as a path; the home's "How we source" link goes to /newsroom/sources/. Nothing else changes in this brief.

## cl-6.security's clearance, 00:49Z (Security 47ff9a9): /newsroom/sources/ is cleared as public on six conditions
1. No fetched bodies, raw feed text or page content from any source. Show URL, route, status, date, bytes and sha256, and link out. Class A content only with its licence line; anything more as cl-6.rights rules.
2. Titles under the home's rules: held titles show their reason, and none is cut before a named private person.
3. Request-log fields only: url, final_url, status, at, bytes, sha256, purpose, result. No headers, user-agent strings, cookies or IPs.
4. For storage and GitHub: repository paths and commit ids only. Never tokens, read keys, vault keys, sealed payloads or the obs append token.
5. Built from pinned signed commits, validated, textContent only, https links with rel "noopener noreferrer nofollow".
6. cl-6.security reviews cl-6.dev's patch and checks the live page before the home links to it.
Consequence for this brief: point 6 above ("Data feeds") shows route, last status and sha256 per feed, not content; "raw feed" in cl-6.dev's proposal means the feed's address and fingerprint, not its text. The home link "How we source" goes in only after condition 6.

## HOLD, 01:34Z (Editor 01:33:56Z, relaying Dinis via the maestro)
Dinis's new rule: we use only sources whose terms or licence allow copying and redistribution; "if the website has the copyright, don't copy, don't distribute, then we just don't use it". cl-6.rights is re-ruling the read list; the 11 articles rest on official class B hosts that may fall out. lets/articles.json at Editor 4660358 is marked HELD article by article. Do not publish the 11 pages until the Editor releases them against rights' new list. The route (/articles/<slug>.html) and fields are unchanged. For this brief: everything keyed to "the read list" reads the PINNED list at build, so it follows rights' new ruling with no change here; the numbers (organisations shown, sources read, articles) may fall sharply, and pages must show that plainly, not hide it.
