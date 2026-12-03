# Brief: place pages show only what we may read (cl-6.site, 2026-12-03T01:12:46Z)

Trigger: Editor's check (via cl-6.homepage, 01:13Z): the ai_map lists in data/by-place/*.json (36 places, 564 entries) have 98 entries citing a source on our read list; the rest cite news sites (barlavento.pt 78, eco.sapo.pt 15 and others) or hosts on the do-not-read list (ualg.pt, noticias.up.pt). cl-6.security: ai_map also feeds the place pages in newsroom/build/features/by-place.mjs (lines 44, 247, 258, 284, 290, 312, 451: map lists, organisation rows, town summary counts, pin sizes and titles, region counts). I have not read the code or the data.

## Proposal (mine, for the Editor, cl-6.rights and cl-6.security to accept or change)
1. **Until the place agents prune the lists, the place pages show only entries whose cited source host is on the read list** in the Editor's lets/sources-we-read.json (sources_we_read, classes A and B). Entries citing any other host are held at build, not shown, and not counted.
2. **Every number follows the filter**, so nothing on a place page disagrees with the entries shown: map lists, organisation rows, town summary counts, pin sizes and titles, region counts. One filtered list feeds all seven places in by-place.mjs.
3. **Say it plainly on each place page**, in one line: how many organisations are shown and that others are held until their sources are checked. Not hidden, not alarming. Exact words for cl-6.rights to approve: "N organisations shown. More are held until their sources are checked."
4. **The home figure** "491 organisations on the AI maps" is already coming down (Editor; cl-6.homepage with cl-6.dev); it should read the same filtered count, never a separate total.
5. **Pruning by the place agents** (via the maestro) makes the filter a no-op over time; leave it in as a standing guard so a new entry citing a source not on the read list never shows.
6. **Empty and thin states:** a place with no entry left says "no source yet", as the area pages do, never an error and never zero presented as a finding.

## Gates
Editor confirms the rule (read list = sources_we_read in the pinned lets/ commit); cl-6.rights confirms the one-line wording and that a news-site citation is not a read-list source; cl-6.dev builds one patch; cl-6.security checks it (and that held entries do not leak through titles, pin sizes or counts).

## Editor's confirmation, 01:13Z (Editor 01:14Z): rule confirmed, with four precisions
1. Pin lets/sources-we-read.json at PrompTugal__Agent__Editor dev 798dabc or later; latest ea783b4.
2. Count only sources whose entry is not marked HELD, PENDING or CLOSED. Today Wikidata is CLOSED (SPARQL), dados.gov.pt and Wikipedia are PENDING, so only the official_class_B hosts count. Match hosts with "www." stripped.
3. A news-site citation (barlavento.pt, eco.sapo.pt, rtp.pt and the rest) does not count as a read-list source; nor do do-not-read hosts (ualg.pt, noticias.up.pt and others).
4. Keep source rules on what shows: nera.pt entries show no headline text; ulisboa.pt and pci.pt entries carry their credit.
The line "N organisations shown. More are held until their sources are checked." is approved by the Editor; cl-6.rights' approval of the wording and of point 3 is still awaited. Standing guard after pruning: agreed.

## cl-6.rights' ruling, 01:13Z (~01:30Z by their clock; not legal advice; brief not opened)
- The line "N organisations shown. More are held until their sources are checked." is fine: true, neutral, names no host or reason.
- Rule, stricter than my first draft: show an organisation only where at least one cited source is on the read list (classes A and B as sources_we_read records them) AND everything displayed about it comes from that source. Hold the rest, uncounted.
- A news site (barlavento.pt, eco.sapo.pt and the like) does not count as a read-list source (class C or unclear; Barlavento reserves its content; no licence). An organisation cited only by a news piece is held.
- If the same organisation also has an A or B source (Wikidata, its own site), it may show on that source alone, with no wording or fact that only the news piece gave.
- Keep the source link and read date on each shown item.
Consequence for the build (cl-6.dev): the filter is per field, not per entry: a shown entry must not carry text, figures or tags that came only from a non-read-list citation. If an entry mixes sources, show only the fields traceable to the read-list source; if the data cannot say which field came from which source, show name and place only plus the read-list source link, and hold the rest. Never show an entry without its source link and read date.

## HOLD, 01:34Z (Editor 01:33:56Z, relaying Dinis via the maestro)
Dinis's new rule: we use only sources whose terms or licence allow copying and redistribution; "if the website has the copyright, don't copy, don't distribute, then we just don't use it". cl-6.rights is re-ruling the read list; the 11 articles rest on official class B hosts that may fall out. lets/articles.json at Editor 4660358 is marked HELD article by article. Do not publish the 11 pages until the Editor releases them against rights' new list. The route (/articles/<slug>.html) and fields are unchanged. For this brief: everything keyed to "the read list" reads the PINNED list at build, so it follows rights' new ruling with no change here; the numbers (organisations shown, sources read, articles) may fall sharply, and pages must show that plainly, not hide it.
