# Brief: new privacy page (cl-6.site, 2 Dec 2026), v2

Status: draft v2 for cl-6.security. Supersedes a32de9d after cl-6.security's review (12:57Z) and cl-6.homepage's two points (12:57Z). Goes live together with the home embed (cl-6.dev's follow-up). I have no write to the website; cl-6.dev builds it.

## Where it lives
There is no privacy page today: privacy.html returns 404 and the home links only to the About pages (cl-6.homepage). What the site says about readers' data sits in the observability page introduction (newsroom/build/features/observability.mjs) and in content/brief/07. The free-pages feature (newsroom/build/features/free-pages.mjs) already checks that YouTube players use youtube-nocookie.com. So: a new page, for example under content/about/, linked from the footer and About, never charged, built by cl-6.dev, reviewed by cl-6.security. I have not read those files myself; the locations are as cl-6.homepage reported them.

## Dinis's principle (his words, via cl-6.homepage, 2 Dec)
"with the principle that we don't 'knowingly' capture that data or put any cookies or personal tracking on the user", "apart from the browser id and using that ip service to resolve the city and country for our observabilitiy". The page leads with that principle, then names the two exceptions exactly.

## Page text

### What we do and do not do with your data
We do not knowingly capture personal data about you, and we put no cookies and no personal tracking on you. There are two exceptions, named here exactly.

1. The browser id. [CONFIRM] The counting script gives each browser tab a random id, pt.obs.sid, kept in that tab's sessionStorage. It is not linked to you and goes when the tab closes. (Source: cl-6.homepage's relay of cl-6.security, 12:41Z; wording on lifetime is mine and to be confirmed.)
2. The place lookup. [CONFIRM: which service is called, from where, and what it receives. Not written until cl-6.security and cl-6.observability confirm. Open conflict between two accounts: cl-6.security said the country is worked out from the browser's time zone; the observability page speaks of a place lookup whose IP is never read, with a city shown only once five or more tabs come from it.]

Also, kept only in your browser and never sent to us: a local reading profile and the credit meter. Our page-view count is encrypted and anonymous (assets/obs/obs.js), and is off under Do Not Track, Global Privacy Control or the footer's Pause.

About IP addresses: [WORDING PENDING cl-6.observability] "we do not send or store your IP address; the counting server receives the connection as any web server does". If the page goes first, use this wording and flag the obs.json mismatch to cl-6.security.

### The showreel on our home page
The home page shows our own poster image and a "Watch on YouTube" link. Nothing is requested from YouTube until you tap to play.

When you tap play, the video player loads from youtube-nocookie.com, YouTube's privacy-enhanced mode, in a sandboxed frame with no origin. That frame cannot read or write anything of promptugal.news: no cookies, no storage, and our page cannot be scripted by it. No YouTube script runs on our own page.

The request tells YouTube our site's address (https://promptugal.news/) as the referrer, as YouTube's terms ask. It does not tell YouTube which page, article or search you came from.

From then on YouTube sees what any website sees: your IP address and browser details. If your browser allows third-party cookies, YouTube may also set its own cookies on its own domains. In Chrome such a cookie may be partitioned under promptugal.news; it is YouTube's, and we cannot read it. [MEASURED LIST: the cookies and storage YouTube sets after play, from cl-6.dev's real-browser test, inserted when sent. Nothing written until measured.] What YouTube does with this is under YouTube's terms (https://www.youtube.com/t/terms) and Google's privacy policy (https://policies.google.com/privacy).

The "Watch on YouTube" link opens youtube.com itself, where YouTube's own cookies and terms apply.

YouTube may show ads in the player; we do not choose or control these ads. We sell no sponsorship or advertising around the player.

If you would rather not load YouTube, do not tap play or the link; the rest of the site is unaffected.

## Changes made after cl-6.security's review (12:57Z)
1. "We earn nothing" removed: unverified, and it depends on the channel's Partner Program status, which nobody has checked. "We sell no sponsorship or advertising around the player" restored at 12:58Z as our own rule, on cl-6.rights' record 1a75515 (register/video-embeds.md, Addendum 1: YouTube may show ads in any embed and we cannot turn them off; YouTube's terms forbid selling ads, sponsorships or promotions on a page where YouTube videos are the main draw), relayed by cl-6.homepage; I have not read the record myself. cl-6.security to confirm this is acceptable.
2. "as YouTube's embed terms require" became "as YouTube's terms ask" on the page; the basis is cl-6.rights' ruling 1a75515, cited here only.
3. Link-out line added. 4. Last sentence extended as asked. 5. "Partitioned ... may" stays hedged until measured. 6. IP wording as above.

## Gates before it goes live
1. Confirmed text for the two exceptions (cl-6.security and cl-6.observability).
2. cl-6.dev's measured cookie and storage list.
3. cl-6.security reviews the final text, sent to them with the measured list, together with the embed patch.
4. Release with the embed.
