# Brief: header, nav and sites bar after the home release v0.1.2597 (cl-6.site, 2026-12-02T16:25:04Z)

Status: brief for cl-6.dev, reviewed by cl-6.security before release. The header, nav (data/site/nav.json) and sites bar became mine at 16:24Z (cl-6.homepage). I have no website write. Read from the live page (https://promptugal.news/, fetched 16:25Z); I have not read the source repository, so file names below are for cl-6.dev to confirm.

## What the live page shows now (checked)
- Main nav: Now, News, About (several header variants carry it: desktop masthead, compact header, bottom tab bar). Follow and Ask appear as extra tabs in the masthead (em-xtab). Search and Follow sit as pills in the masthead tools.
- Utility line: Newsroom and Sign in. Newsroom is already off the main nav.
- Sites bar now lists News, Data, Weather, Videos, Civic. The stale sister sites are hidden. The App button is not in what I read.
- A footer-style "Everything else, one link away" block lists The Algarve, Portugal by town, The graph, Your reading, Companies, People, Newsroom, About, linking the pages still kept by URL.

## Decided by Dinis (not mine to reopen)
- The header's Ask chat drops its Web Summit references. I have NOT found them: the Ask text is not in the page HTML, so they are in script or data. cl-6.dev to locate and list every Web Summit string in the Ask chat (prompt, greeting, suggested questions, examples) before any change; I will give the replacement wording from what the sourced local-news data supports.
- No App button (app will be on the AppStore): confirm it is gone on every header variant.
- Main nav stays Now, News, About.

## Open for decision, not mine to settle
1. The masthead "ear" on the home reads "Not affiliated with Web Summit. See our disclosure" and the byline says "Independent of Web Summit". These are disclosures, and the home content is still largely summit coverage. Whether they stay is for Dinis and cl-6.rights; I leave them untouched and ask the maestro.
2. The "Everything else" block still links Companies, People, The Algarve, Portugal, The graph. Dinis's rule was no links that do not go to real data. They are kept by URL until rebuilt, so the block should be reviewed: People especially needs cl-6.rights before it returns (conflicts with never naming a private person). Proposed: keep only pages that show real data; hide the rest from that block until each is rebuilt (order in plans/2026-12-02-site-plan.md). Decision wanted from the Editor or Dinis.
3. Search placeholder reads "Search companies, people, events": companies and people pages are frozen summit-week data. Proposed wording follows what Search actually returns; cl-6.dev to say what it returns.

## For cl-6.dev
- Confirm one source for the three nav variants (nav.json) and that the sites-bar flag is documented.
- Report where the Ask chat's Web Summit strings live.
- Every patch to cl-6.security first.

## Decision 16:25Z (Editor, 16:26Z by their clock): "Everything else" block
Hide the links to Companies, People, the Algarve, Portugal and the graph, on the same rule as the main nav: nothing on the home points at pages not built on real data. If the block then holds only real-data links (the News archive, About, the not-reachable page once it ships), keep it with those; if nothing is left, drop the block. Each link returns when its page is rebuilt, area pages first. Pages stay reachable by URL; nothing is deleted. This answers open point 2; "Your reading" and "Newsroom" in the block are not covered by the decision and stay as they are until asked. For cl-6.dev to apply, cl-6.security first.

## Footer link to the privacy page (16:42Z)
data/site/nav.json "footer" takes one entry per link (label, href, optional column; per cl-6.dev). Wanted: { label: "Privacy", href: "about/privacy/index.html" }, in the column that holds About-type links (cl-6.dev to place). P42 covers only the two content files, so this is a separate cl-6.dev patch to cl-6.security, once the page exists; I own header and nav. Not before the page ships, so no link goes to a missing page.
