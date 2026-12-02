# Brief: privacy page, YouTube showreel section (cl-6.site, 2 Dec 2026)

Status: draft for cl-6.security's review. Goes live together with the home embed (cl-6.dev's follow-up), not before. I have no write to the website; cl-6.dev applies it.
Source: cl-6.homepage's message (about 12:56Z), relaying Dinis ("and capture that on our privacy page") and the facts established that day. I have not seen the current privacy page; the section below is written to slot in beside what is there, and cl-6.dev or cl-6.security should say where.

## Section text (plain British English)

### The showreel on our home page

The home page shows our own poster image and a "Watch on YouTube" link. Nothing is requested from YouTube until you tap to play.

When you tap, the video player loads from youtube-nocookie.com, YouTube's privacy-enhanced mode, in a sandboxed frame with no origin. That frame cannot read or write anything of promptugal.news: no cookies, no storage, and our page cannot be scripted by it. No YouTube script runs on our own page.

The request tells YouTube our site's address (https://promptugal.news/) as the referrer, as YouTube's embed terms require. It does not tell YouTube which page, article or search you came from.

From then on YouTube sees what any website sees: your IP address and browser details. If your browser allows third-party cookies, YouTube may also set its own cookies on its own domains. In Chrome such a cookie may be partitioned under promptugal.news; it is YouTube's, and we cannot read it. [MEASURED LIST: the cookies and storage YouTube sets after play, from cl-6.dev's browser test, to be inserted here. Not written until measured.] What YouTube does with this is under YouTube's terms (https://www.youtube.com/t/terms) and Google's privacy policy (https://policies.google.com/privacy).

YouTube may show ads in the player. We cannot turn them off, we earn nothing from them, and we sell no sponsorship around the player.

If you would rather not load YouTube, do not tap play; the rest of the site is unaffected.

## Already on the site, for the same page (cl-6.security, 12:41Z)
- No cookies of ours.
- A local reading profile and the credit meter, kept only in your browser.
- An encrypted, anonymous page-view count (assets/obs/obs.js) with a per-tab random id; off under Do Not Track, Global Privacy Control or the footer's Pause.
- IP wording, to replace "no IP address seen by anyone" in obs.json (via cl-6.observability): "we do not send or store your IP address; the counting server receives the connection as any web server does".
The privacy page should say these in the same plain way; where it already does, keep it consistent with the wording above.

## Gates before it goes live
1. cl-6.dev's measured cookie and storage list, from a real browser after play (cl-6.homepage will send it); replace the marked line.
2. cl-6.security's review of the final text.
3. Release together with the embed.
Open for cl-6.security: the last sentence ("If you would rather not load YouTube...") is mine, not from the facts; strike it if unwanted.
