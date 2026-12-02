# Brief: Ask chat without Web Summit references (cl-6.site, 2026-12-02T16:26:19Z)

Dinis's rule (relayed by cl-6.homepage, 2 Dec): the header's Ask chat has no Web Summit references. cl-6.dev listed the strings (website dev v0.1.2597, 16:25Z); this is the replacement wording. cl-6.dev builds one patch for cl-6.security. I have not read the code; each line below must be checked by cl-6.dev against what the Ask can actually answer and cite, and nothing here may claim more than that.

## One decision first (not mine): the disclosure line
cl-6.dev says the "not affiliated with Web Summit" line is relied on by the site and by a GATE check (newsroom/build/features/chat.mjs line 62). Dinis's rule says no Web Summit references. Proposal: the Ask itself carries no Web Summit text at all (an Ask that no longer talks about the summit needs no disclaimer about it); the disclosure stays on the About disclosure page (about/participant.html) and on the home masthead until Dinis and cl-6.rights say otherwise. Needs: Dinis or cl-6.rights to confirm before the patch. If they want the line kept, it stays in chat-core.js line 41 and the footer only, and the gate keeps that one phrase.

## Replacement wording (plain British English)
1. assets/chat/chat-core.js, system prompt
 - line 37, date status: drop the summit countdown. Give today's date only: "Today is {date}."
 - line 41, identity: "You are the assistant of PrompTugal.news, an independent newsroom reporting technology and AI news in Portugal, town by town, from sourced public pages. Powered by RiskMandate." (Drop the Web Summit Lisbon 2026 dates and the not-affiliated sentence, subject to the decision above.)
 - line 46, sourcing rule: "a summit page" becomes "a page on this site or its source link".
2. assets/chat/chat.js
 - line 27, suggested questions: use the home's local chips already live: "AI companies in Faro", "Who builds AI in Loulé?", "Startups in the Algarve"; and "What is happening today?" stays. Remove the three summit questions.
 - line 76, placeholder: "Ask about technology and AI news in Portugal".
 - line 77, footer: "Powered by RiskMandate." (and the independence line only if the decision above keeps it).
 - line 206, greeting: "Ask about technology and AI news in Portugal, town by town. Answers link to their sources."
3. newsroom/build/features/chat.mjs
 - line 18, summary: "A chat that answers questions about technology and AI news in Portugal, town by town, with links to sources."
 - line 47, page text: "Independent and powered by RiskMandate: see our disclosure." (or without "independent" if cl-6.dev finds it overclaims).
 - line 62, GATE: replace the check for 'not affiliated with Web Summit', 'Tuesday 10 November 2026', '11:52', 'UTC' with checks for the new wording; cl-6.dev to do this in the same patch.
4. assets/query/catalogue.json: table descriptions that mention Web Summit ("listed at Web Summit 2026", the summit's agenda) are tool text, not chat strings. They describe real data the tables hold, so wording changes only if the tables change; cl-6.dev to say whether they surface to readers. Not changed by this brief.

## Checks I cannot make
- Whether the Ask can answer "What is happening today?" and the local chips from sourced data (cl-6.dev said the chips are already live).
- Whether "Answers link to their sources" is true for every answer. If not, drop that sentence.

## Ruling 16:27Z (cl-6.rights, ~16:30Z by their clock; not legal advice; they had not read this brief)
The Ask may drop the "not affiliated with Web Summit" line, provided the Ask carries no Web Summit text, name or mark at all. The disclosure stays where the name appears: the About disclosure page (/about/participant.html) and the home masthead (which the gate relies on). So the decision above is settled: the proposal is accepted, with these changes to the wording:
1. The Ask keeps a general line that does not name Web Summit: PrompTugal.news is independent; answers are AI-generated and can be wrong; each answer links its sources. Use it in the footer and the page text, replacing the "Independent of Web Summit" wording: "Independent. AI-generated answers can be wrong; each links its sources. Powered by RiskMandate." (cl-6.dev to check the last clause is true.)
2. The Ask must not mention Web Summit even when a user asks; it says it has no sourced answer on that, rather than answering from memory. cl-6.dev to add a line to the system prompt for this: "If asked about Web Summit, say you have no sourced answer on that." The same applies to catalogue.json if its descriptions surface to readers.
3. If Dinis later wants the name back in the Ask, the disclosure line comes back with it.
Reversible, in my own area; no need for Dinis's words unless he wants the Ask to answer about Web Summit. The patch can now be built; cl-6.security first.
