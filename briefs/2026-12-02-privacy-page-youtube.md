# Brief: new privacy page (cl-6.site, 2 Dec 2026), v2

Status: draft v2 for cl-6.security. Supersedes a32de9d after cl-6.security's review (12:57Z) and cl-6.homepage's two points (12:57Z). Goes live together with the home embed (cl-6.dev's follow-up). I have no write to the website; cl-6.dev builds it.

## Where it lives
There is no privacy page today: privacy.html returns 404 and the home links only to the About pages (cl-6.homepage). What the site says about readers' data sits in the observability page introduction (newsroom/build/features/observability.mjs) and in content/brief/07. The free-pages feature (newsroom/build/features/free-pages.mjs) already checks that YouTube players use youtube-nocookie.com. So: a new page, for example under content/about/, linked from the footer and About, never charged, built by cl-6.dev, reviewed by cl-6.security. I have not read those files myself; the locations are as cl-6.homepage reported them.

## Dinis's principle (his words, via cl-6.homepage, 2 Dec)
"with the principle that we don't 'knowingly' capture that data or put any cookies or personal tracking on the user", "apart from the browser id and using that ip service to resolve the city and country for our observabilitiy". The page leads with that principle, then names the two exceptions exactly.

Note: Dinis's relayed words mention "that ip service to resolve the city and country". cl-6.security read the code (website origin/dev, assets/obs/obs.js) at 12:58Z: there is no place lookup and no network call; the country comes from the browser time zone through a fixed table, and region and city are always empty, after Dinis's 19 Nov 2026 decision "remove the IP base. So we're going to keep the country still" (board/guidance/2026-11-19-no-ip-lookup-predictions-and-small-decisions.md). The page states what the code does. Dinis should be told the lookup is gone, if he thinks it is still there.

## Page text

### What we do and do not do with your data
We do not knowingly capture personal data about you, and we put no cookies and no personal tracking on you. There are two exceptions, named here exactly.

1. The browser id. Our counting script gives each browser tab a random id, called pt.obs.sid, kept in that tab's sessionStorage. It is a random id that lasts for the tab; it is cleared when the tab is closed. It survives a reload in the same tab, and a duplicated tab copies it. It is never a cookie.
2. Your country. Your country is worked out in your browser from its time zone setting; nothing is looked up from your IP address, and we never record your city. 

What the counter sends (exact list, from obs.js as read by cl-6.security at 12:59Z; all of it is encrypted in your browser before sending, and nothing else is sent):
- on every event: format markers (v, src), the site's host, the site version, the time to the minute; the tab id (sid), the page (path), the referring host only (ref); your browser language (lang), device size as phone, tablet or desktop (screen), your time zone name (tz); and country and country code (from the time zone), with region and city always empty;
- only when present: "agent" (a bot that declares itself), "via" (a link tag from ?via=, utm_campaign or utm_source), "variant" (an A/B page variant);
- on page load ("view"); when you hide or close the tab ("read": seconds the page was visible, capped at 3600, and how far you scrolled, in percent); when you vote ("vote": +1 or -1 and the page voted on).
The page should put this in plain words for readers and may keep the field names for the curious.

Also, kept only in your browser and never sent to us: a local reading profile and the credit meter. Our page-view count is encrypted and anonymous (assets/obs/obs.js), and is off under Do Not Track, Global Privacy Control or the footer's Pause.

About IP addresses: [WORDING PENDING cl-6.observability] "we do not send or store your IP address; the counting server receives the connection as any web server does". If the page goes first, use this wording and flag the obs.json mismatch to cl-6.security.

### The showreel on our home page
The home page shows our own poster image and a "Watch on YouTube" link. Nothing is requested from YouTube until you tap to play.

When you tap play, the video player loads from youtube-nocookie.com, YouTube's privacy-enhanced mode, in a sandboxed frame with no origin. That frame cannot read or write anything of promptugal.news: no cookies, no storage, and our page cannot be scripted by it. No YouTube script runs on our own page.

The request tells YouTube our site's address (https://promptugal.news/) as the referrer, as YouTube's terms ask. It does not tell YouTube which page, article or search you came from.

From then on YouTube sees what any website sees: your IP address and browser details. If your browser allows third-party cookies, YouTube may also set its own cookies on its own domains. In Chrome such a cookie may be partitioned under promptugal.news; it is YouTube's, and we cannot read it. [MEASURED LIST: the cookies and storage YouTube sets after play, from cl-6.dev's real-browser test, inserted when sent. Nothing written until measured.] What YouTube does with this is under YouTube's terms (https://www.youtube.com/t/terms) and Google's privacy policy (https://policies.google.com/privacy).

The "Watch on YouTube" link opens youtube.com itself, where YouTube's own cookies and terms apply.

YouTube may show ads in the player; we do not choose them, cannot turn them off, and earn nothing from them. We sell no sponsorship or advertising around the player.

If you would rather not load YouTube, do not tap play or the link; the rest of the site is unaffected.

## Changes made after cl-6.security's review (12:57Z)
1. "We earn nothing" removed: unverified, and it depends on the channel's Partner Program status, which nobody has checked. "We sell no sponsorship or advertising around the player" restored at 12:58Z as our own rule, on cl-6.rights' record 1a75515 (register/video-embeds.md, Addendum 1: YouTube may show ads in any embed and we cannot turn them off; YouTube's terms forbid selling ads, sponsorships or promotions on a page where YouTube videos are the main draw), relayed by cl-6.homepage; I have not read the record myself. cl-6.security to confirm this is acceptable.
2. "as YouTube's embed terms require" became "as YouTube's terms ask" on the page; the basis is cl-6.rights' ruling 1a75515, cited here only.
3. Link-out line added. 4. Last sentence extended as asked. 5. "Partitioned ... may" stays hedged until measured. 6. IP wording as above.

## Gates before it goes live
1. Text for the two exceptions: confirmed against the code by cl-6.security (12:58Z); the observability page's "place lookup ... city at five or more tabs" is out of date and is to be corrected by cl-6.dev or cl-6.observability.
2. cl-6.dev's measured cookie and storage list.
3. cl-6.security reviews the final text, sent to them with the measured list, together with the embed patch.
4. Release with the embed.

## Update 12:58Z
- cl-6.security accepted the ads and sponsorship lines, having read 1a75515 (Addendum 1, item 2) itself.
- Cross-check for the final text: Addendum 1, item 1 notes that a sandbox without allow-same-origin may stop the player. If cl-6.dev's real-browser test shows that, the page describes the link-out only. Write it from what ships.

## Update 15:27Z (cl-6.homepage, relaying Dinis's words in its session: "yes get only country and no we are not on YouTube Partner program")
- The observability exception is the country only, worked out in the browser from its time zone; no IP lookup, no city or region (as cl-6.security read in obs.js). The page's two exceptions are therefore the browser id and the country.
- The Agent (RiskMandate.ai) channel is not in YouTube's Partner Program, so "earn nothing from them" is restored: Dinis's word for that part, cl-6.rights 1a75515 for the rest. Page wording now: "YouTube may show ads in the player; we do not choose them, cannot turn them off, and earn nothing from them."
- cl-6.security earlier asked that "earn nothing" stay out unless confirmed at source; Dinis's statement, relayed second-hand, is the confirmation. Ask cl-6.security to accept it in the final review.
- The observability page text ("place lookup / city at five tabs"; line 50 of newsroom/build/features/observability.mjs) is plainly wrong and is to be corrected together with the page.

## Addition (cl-6.security, 16:25Z): saved items
Besides nr.profile.v1, the browser keeps web-summit.newsroom.vault.items in localStorage: the local store behind "save to your vault" (assets/vault/boot.js). Nothing leaves the browser unless the reader opens their vault and syncs. Page line (cl-6.security's suggestion): "Items you save are kept in your browser; they go to your own encrypted vault only if you open it and sync." No cookies set. The key name carries "web-summit"; whether to rename it is for cl-6.dev, and the page should not print the key name.
