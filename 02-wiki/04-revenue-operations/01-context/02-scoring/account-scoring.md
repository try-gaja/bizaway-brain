---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.bizaway.com/it/clients · 05-projects/complete-your-brain/history.md -->

**How well an account fits BizAway, from 0 to 100, read from outside: how many of its people travel, across how many countries and offices, and whether someone there books trips by hand today.** The weights are our reading of the eight case studies, the customers the CEO names and the travel manager job ads, built on 2026-11-26, and are re-derived after the first 30 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | [HYPOTHESIS] Headquarters or main offices in Italy or Spain, about 35% and 25 to 28% of the customer base in the CEO's words of 2025-09-29, **10** | The Netherlands, the Nordics, France, the German-speaking countries, Portugal, Poland, the UAE, **5** | Outside the markets BizAway sells in, **0** |
| 2 | Industry | [HYPOTHESIS] People travel to clients and sites: audit and consulting, engineering, pharma, banking, real estate, fintech; a sports club or an NGO, **5** | Software and services with sales teams on the road, **3** | Work done at one site, **0** |
| 3 | Size | [HYPOTHESIS] 50 to 1,000 employees, **25** | 20 to 49, or above 1,000, **13** | Under 20, **0** |
| | | Bookings under one policy: 50 to 500 employees | | |
| | | One programme across entities: above 1,000 employees, the sweet spot moves there | | |
| | | Groups and missions: a professional club, league or federation, or an NGO with staff on missions, whatever the headcount | | |
| 4 | Offices and entities | [HYPOTHESIS] Offices or legal entities in two or more countries, **10** | Several offices in one country, **5** | One office, **0** |
| 5 | The role that opens the door | [HYPOTHESIS] An office manager, executive assistant, travel manager or HR travel role, hired in the last twelve months, **10** | Present, **5** | Absent, **0** |
| 6 | Bookings done by hand | [HYPOTHESIS] A job ad of an assistant or office manager that lists "organizzazione trasferte" or travel bookings among the duties: someone books trips for others by hand today, **20** | Many roles that travel by contract, field sales, consultants, site engineers, **10** | No sign of travel in the ads, **0** |
| 7 | Funding or momentum | [HYPOTHESIS] A round, an acquisition or a new country in the last six months, **10** | In the last twelve, **5** | Older or none, **0** |
| 8 | Hiring roles that travel | [HYPOTHESIS] Several open roles that travel, sales, consulting, field engineering, **10** | One, **5** | None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The headquarters and offices on the LinkedIn company page |
| Industry | The LinkedIn industry and the company's own site |
| Size | The LinkedIn headcount |
| Offices and entities | The LinkedIn locations, the company's contact page, the legal entities in its footer |
| The role that opens the door | LinkedIn people search by title at the company |
| Bookings done by hand | The company's job ads on LinkedIn and its careers page |
| Funding or momentum | Funding databases and the press |
| Hiring roles that travel | The company's open roles on LinkedIn and job boards |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
