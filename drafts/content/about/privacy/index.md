---
title: Privacy
path: about/privacy/index.html
summary: What we collect about readers (very little), what stays in your browser, and what happens if you use Ask or follow the YouTube link.
---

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
