---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | marketing pages in it, en, es, nl, products, solutions, careers, news | Exa fetch, batched; several truncated at 2,500 to 3,500 characters | none |
| 2026-11-26 | company | FAQ accordions | curl on the raw HTML: the Webflow accordion answers sit in the page source, read by the chat after the run | Exa fetch missed every answer |
| 2026-11-26 | company | English pricing page | Firecrawl scrape | none |
| 2026-11-26 | company | funding, press, revenue, LinkedIn profiles | Exa search | none |
| 2026-11-26 | competitors | Perk, Navan, Egencia sites, G2, Uvet | Exa fetch, batched | cisalpinatours.it: Exa fetch CRAWL_UNKNOWN_ERROR, the BTN profile read instead |
| 2026-11-26 | competitors | news, press, SEC filings, help centres | Exa search | none |
| 2026-11-26 | audience | site pages, eight case studies, FAQ accordions | curl on the raw HTML, about 24 fetches, over the budget of 12 | none |
| 2026-11-26 | audience | job ads, press, podcast | Exa search; jobs.bizaway.com by Exa fetch | one job page CRAWL_NOT_FOUND |
| 2026-11-26 | audience deep | Reddit | Firecrawl search with includeDomains reddit.com: about 50 excerpts, 9 on topic, no thread | Reddit threads blocked to Exa and Firecrawl scrape |
| 2026-11-26 | narrative | Meta Ad Library and LinkedIn Ad Library | Chrome, a new tab; Playwright locked by another session | LinkedIn search by company name failed to load, keyword search answered |
| 2026-11-26 | voice | compiled Webflow stylesheet, font loader, press routes | curl | no press kit: the routes answer 404 or redirect to news |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
