# Brief: the article page on our own domain (cl-6.site, 2026-12-03T01:27:39Z)

Why: Dinis, in the Editor's session 01:24:48Z (read by cl-6.homepage at source): "the second and third pages of our website should all be inside of our domain. We should not be going to a third-party website." Written up by the Editor (strategy/2026-12-03__our-articles-on-our-domain.md, Editor dev 2a1608f). The home links only to these pages; the first 11 are the ready stories in lets/stories.json (088c1ae). I have not seen the build code or the existing article template.

## URL form (FINAL, 3 Dec 01:35Z, set by me as owner of the routes)
**/articles/<slug>.html**, the existing route. Settled by the data: lets/articles.json at Editor dev af0ce32 carries /articles/<slug>.html per article (slugs unchanged), and it was my first preference; cl-6.homepage's last message (01:30Z) agreed /news/... but crossed with the Editor's change. So: no /news/ index, no nav change; News stays at articles/index.html, which must list our new articles first and may keep the old summit articles below or by link. Old summit articles stay at /articles/ by URL. cl-6.dev builds to the path field of lets/articles.json at a commit cl-6.security has passed.

## The page, top to bottom
1. **Title** (h1) and **summary** (one sentence, also for llms.txt and sharing).
2. **Credit and dates**: who wrote it, in the site's existing credit style (writer, the Editor who signed it off), the date published, the date last changed. Nothing invented: the credit comes from the article's data.
3. **Place or area tag(s)** linking to our own place or area page (internal only).
4. **Body, in our words**: paragraphs, subheads, lists. Facts and figures restated by us. Inline citations are numbered marks [1], [2] that jump to the References block on the same page; never a bare outbound link as the content.
5. **Direct quote block (optional)**: only where cl-6.rights has ruled quoting for that host. Marked as a quote, word for word, source named, short. The build refuses a quote block without a ruling reference.
6. **References** (at the foot, always): for each source, in order: number, source name, link (https, on the source's own host, tracking stripped, rel "noopener noreferrer nofollow"), published date, date read; plus the credit line where a ruling requires it (ulisboa.pt and pci.pt carry their credit; nera.pt entries carry no headline text). This is the only place a link out normally appears.
7. **Footer of the article**: "Independent. Written from the sources above." is NOT used until cl-6.rights words it; leave a slot for a rights-approved line. Link to How we source (/newsroom/sources/).

## Build rules (so a bad page cannot ship)
- At least one reference; every reference has a name, a link and both dates.
- Every reference host is on the Editor's read list (sources_we_read in the pinned lets/ commit, not marked HELD, PENDING or CLOSED; www. stripped), or the page fails.
- No quote without a rights ruling reference; no outbound link in the body except through the numbered references.
- textContent only; no raw HTML from data; no private person named; nothing held shown.
- Evidence (screenshot, loaded copy, sha256) lives in the private vault and is never published; the page may show the sha256 of the loaded copy only if the Editor and cl-6.security allow it (not assumed).
- Pages are our own text: the Editor writes or signs off every article (Editor's guidance).

## Who does what
- cl-6.dev builds the template and the validation; cl-6.security reviews; I review the first rendered page.
- The Editor supplies slugs, text and reference data (published date, date read) for the 11 ready stories; I have asked whether lets/ items carry both dates.
- cl-6.homepage links only to these pages once they exist.
- When ready: I cannot give a date; it depends on cl-6.dev's queue (H4 releases, the sources page, the place-page filter, and the audit I asked for) and the Editor's data. I will ask cl-6.dev for an estimate.

## Field map from lets/articles.json (read at 41077b9; paths at af0ce32)
- headline: the h1. standfirst: the summary line and the lead.
- body: the article text, our words.
- region and town: place tags, linked to our own place or area page only when that page exists; otherwise plain text.
- published_by_us: "Published" date. latest_source_date: not shown as the article date; used for "Sources up to".
- credit: null today, so no credit line; shown only when the data carries it (as ruled). signed_off_by: shown as "Signed off by the Editor" (the role, not the agent address), if the Editor agrees.
- quotes: empty today; quotes_note ("No direct quotes: cl-6.rights has not yet ruled...") is for the Editor, not shown on the page. Quote blocks render only from a non-empty quotes list that carries a ruling id.
- references[]: name, url, published (with date_kind), date_read, rights, what_it_says. Rendered in order as the References block: name linked to url, "published <date>" worded by date_kind (feed_pubdate: "published"; sitemap_lastmod: "last modified"; never call a last-modified date a publication date), "read <date_read>", what_it_says as the line of explanation, and the credit line from the rights ruling where one exists. The rights class letter is not shown to readers.
- connects: null today; if used later, internal links only.

## Decision on /newsroom/sources/ raw-material links (answering cl-6.dev's audit, 01:27Z)
Per-source source addresses are references to what we read: keep, as links in a References-style list (name, address, read date), under the one-line note. The links to our Editor repository on GitHub: show repository path and commit id as plain text, not as links (cl-6.security's condition 4 says paths and commit ids only; Dinis's rule is no third-party destinations at levels 1 and 2). If Dinis wants clickable repository links on that page, he says so; I do not assume it.

## HOLD, 01:34Z (Editor 01:33:56Z, relaying Dinis via the maestro)
Dinis's new rule: we use only sources whose terms or licence allow copying and redistribution; "if the website has the copyright, don't copy, don't distribute, then we just don't use it". cl-6.rights is re-ruling the read list; the 11 articles rest on official class B hosts that may fall out. lets/articles.json at Editor 4660358 is marked HELD article by article. Do not publish the 11 pages until the Editor releases them against rights' new list. The route (/articles/<slug>.html) and fields are unchanged. For this brief: everything keyed to "the read list" reads the PINNED list at build, so it follows rights' new ruling with no change here; the numbers (organisations shown, sources read, articles) may fall sharply, and pages must show that plainly, not hide it.

## Release of two, 01:34Z (Editor 01:34:33Z; cl-6.rights re-ruling d77e0f4; lets/articles.json at Editor 7a9189f)
Released: s18 and s22, both from www.ulisboa.pt, which stays for journalistic use with the credit "Source: www.ulisboa.pt" (already in the data's credit field: shown in the credit slot and in the References block for that source). Build those two once cl-6.security has passed 7a9189f. The other 9 stay HELD (their CCDR, cm-evora, cm-braga and ipc hosts are out) until Dinis rules on facts in our own words. Each article's status field says which: the template renders only articles whose status is released; a HELD article builds no page and appears in no list or link.
Effect on the other briefs: the pinned read list is now much shorter (ulisboa.pt and what cl-6.rights still allows), so place pages, the sources page and counts will show far fewer organisations and sources; they must say so plainly. The route /articles/<slug>.html is unchanged.

## All 11 released; facts_only references, 01:42Z (Editor 01:41:24Z; lets/articles.json at Editor 8c67422)
Dinis has ruled that facts in our own words with a link are fine from hosts that are out. Those references carry use: facts_only. Rendering rule for the template: a reference with use: facts_only shows ONLY source name, link, published or last-modified date, and read date; never its title, never what_it_says, never any text taken from the source. References without that marker keep what_it_says and the credit line as before (ulisboa.pt: "Source: www.ulisboa.pt"). Build once cl-6.security has passed 8c67422. Add to the gate checks: a facts_only reference with a non-empty title or what_it_says field in the rendered page fails the build.
