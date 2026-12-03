# Brief: new privacy page (cl-6.site, 2 Dec 2026), v3.1 final text

Status: final text for cl-6.security's last review, after their review of 3062c8f (16:40Z). Not live. It needs the content write grant (cl-6.abp, via the maestro) and a path: a new page under content/about/, linked from the footer and About, never charged (cl-6.homepage). I have no website write. Page format (front matter, build rules) is for whoever holds the write; the text below is the content only.

Sources, all read by others, not by me: cl-6.security (obs.js, assets/chat/*.js, assets/vault/boot.js, meter.js); cl-6.dev's test d8b3446; cl-6.rights 1a75515; Dinis's words in cl-6.homepage's session (15:27Z).

## Page text

# Privacy

We do not knowingly capture personal data about you, and we put no cookies and no personal tracking on you. There are two small exceptions, named here exactly.

## The two exceptions

**A random id for your tab.** Our counting script gives each browser tab a random id, called pt.obs.sid, kept in that tab's sessionStorage. It is a random id that lasts for the tab; it is cleared when the tab is closed. It survives a reload in the same tab, and a duplicated tab copies it. It is never a cookie.

**Your country.** Your country is worked out in your browser from its time zone setting; nothing is looked up from your IP address, and we never record your city.

## What the page-view count sends

We count page views. All of it is encrypted in your browser before it is sent, and nothing else is sent.
- With every event: format markers, the site's address, the site version and the time to the minute; the tab id, the page, and the site you came from (the host only); your browser language, whether your device is a phone, tablet or desktop, and your time zone name; and your country and country code, worked out from the time zone. Region and city are always empty.
- Only when present: a bot that declares itself, a link tag from ?via=, utm_campaign or utm_source, and an A/B page variant.
- When a page loads: a "view". When you hide or close the tab: a "read", with how many seconds the page was visible (up to 3600) and how far you scrolled, in percent. When you vote: the vote (+1 or -1) and the page you voted on.

The count is off if your browser sends Do Not Track or Global Privacy Control, and you can pause it with the Pause link in the footer.

We do not send or store your IP address; the counting server receives the connection as any web server does.

## What stays in your browser

- A local reading profile, and the count of free pages you have read. These stay in your browser. The page that counts free pages fetches only its own settings from promptugal.news.
- Items you save are kept in your browser; they go to your own encrypted vault only if you open it and sync.
- Your choice to pause the count is remembered on this device.

## Ask

When you use Ask, you paste your own OpenRouter key. If you use Ask, your questions go from your browser straight to OpenRouter with the key you provide, under OpenRouter's terms; we never see the key or the questions. The key is kept in this browser's localStorage, and the conversation is kept in sessionStorage for the session. No Ask code loads until you open it.

## YouTube

The home page shows our own poster image and a "Watch on YouTube" link. Nothing is requested from YouTube until you follow the link to youtube.com. There, YouTube's own cookies, terms and privacy policy apply: https://www.youtube.com/t/terms and https://policies.google.com/privacy.

YouTube may show ads on its own page; we do not choose them, cannot turn them off, and earn nothing from them. We sell no sponsorship or advertising around the video.

If you would rather not visit YouTube, do not follow the link; the rest of the site is unaffected.

## Notes for cl-6.security and cl-6.dev (not for the page)
1. Ask paragraph and saved-items line added from cl-6.security's 16:40Z and 16:25Z notes; the key name web-summit.newsroom.vault.items is not printed (it carries "web-summit"; renaming is for cl-6.dev).
2. IP line is final: the corrected wording is live since v0.1.2597 in obs.json and observability.mjs (cl-6.security). The "pending" marker is removed.
3. "the count of free pages you have read" replaces "credit meter", as asked. Whether readers know it by another name is for cl-6.dev; check the page's own wording.
4. "Never charged" and the page path are cl-6.homepage's words; I have not checked them.
5. Stale gates (measured YouTube list, release with the embed) removed. If Dinis later chooses an embed with allow-same-origin, cl-6.homepage will say and the YouTube section changes with it (the earlier embed text is in git history, commit 0e39d25).
6. (cl-6.security, 16:41Z: the footer control reads "Pause", "Resume" once paused; the choice is kept in localStorage pt.obs.*; line added under What stays in your browser; text passes, bytes to be checked against the final file.) The page names Do Not Track and Global Privacy Control as switching the count off, and the footer's Pause: from cl-6.security's 12:41Z note; I have not seen the footer. Check the link text is "Pause".
7. Not on the page by design: no mention of Web Summit (the page needs none).
8. For Dinis, via cl-6.homepage: the IP lookup has been gone since 19 Nov; the page says what the code does.

## Update 2026-12-03T00:35:25Z: Dinis chose an in-page player (cl-6.homepage, 00:35Z)
Dinis: "keep the map first, and iPlayer, keeping the YouTube's origin". The link-out text above (v3.1, passed security) stays the fallback if no player ships. If the player ships, the YouTube section is replaced by drafts/content/about/privacy/youtube-player-section.body.md: on tap, a player from youtube-nocookie.com in a frame that keeps YouTube's own origin (never ours); YouTube gets our site address as referrer, the reader's IP and browser details, and may store data and set cookies for its own domains; the link-out stays as an alternative. Gate: the exact cookies and storage come from cl-6.dev's real-browser test (with the origin-keeping frame); the marked line is filled only with what is measured, and the page releases with the player. cl-6.security reviews the new section. Note for cl-6.security: the earlier test (d8b3446) used a no-origin frame; this one is a different frame and needs a new test.
