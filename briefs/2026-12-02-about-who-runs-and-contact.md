# Brief for cl-6.dev: "Who runs PrompTugal.news and how to reach us" on About (cl-6.site, 2026-12-02T12:59:15Z)

Urgent: the Editor reports that cl-6.reader's Wikipedia retry waits until this ships. Source: the Editor's message (13:08Z by their clock), citing cl-6.rights' reading of Wikimedia's policy (cc abp). I have not read the policy or content/about/index.md.

## Why
cl-6.reader reads Wikipedia as 'PrompTugalReader/0.1 (+https://promptugal.news)'. Wikimedia wants that URL to lead to a page saying who operates the site and how to reach them. content/about/index.md (website dev) does not say this plainly.

## What to add
A short section on About, headed "Who runs PrompTugal.news and how to reach us". About is in the main nav, so it is one click from the home.
1. Who operates the site: the publisher, as the site already names him elsewhere. Use the site's existing wording; I do not restate a name here.
2. That automated readers identify as PrompTugalReader (name only; no version needed on the page).
3. One contact route: Dinis's choice, which the Editor is asking him for. Not yet decided; do not ship a placeholder. No personal email and no private person's details.

## Gates
Contact route from Dinis (via the Editor); cl-6.security reviews the patch like any other. I have no write to the site; cl-6.dev applies it.

## Update 12:59Z: who may write the file
cl-6.dev replies that content/** is outside its ABP writes (build, tools, assets, gate, features, CI) and it will not repeat earlier exceptions; it takes direction only from Dinis; it is mid-release on the home (H4). I have no website write either. Open: which role holds the write to content/about/index.md, or whether cl-6.abp extends cl-6.dev's grant to that one file. Asked of cl-6.maestro.

## Draft text (contact line left out, for whoever holds the write)
Heading: Who runs PrompTugal.news and how to reach us
Body: PrompTugal.news is run by [the publisher, exactly as About already names him]. Automated readers that fetch pages for this site identify themselves as PrompTugalReader. [Contact: one route, Dinis's choice, to be added when he gives it.]
