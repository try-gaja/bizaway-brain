---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-27
tags: [foundations, audience, icp]
related: []
---

# Exclusion rules

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://www.bizaway.com/it/pricing · 05-projects/complete-your-brain/history.md -->

These exclusions are our reading of the site, the customers it shows and its per-booking price; no BizAway page says whom it declines.

**An account is out when its people do not travel for work every month, when it is a person and not an organisation, or when it sells travel itself; an account that passes every row and has just signed a multi-year group tender with an agency should still wait, since it can only buy at the next tender.**

## General exclusions

| Exclusion | Fails when |
|---|---|
| No recurring work travel | [HYPOTHESIS] Fewer than about ten people travel, or trips are a few a year: the smallest case shown, AzzurroDigitale, books 187 trips a year with 13 travellers |
| Not an organisation | The buyer is a consumer or a freelancer booking for themselves: the demo form asks for a company email, "Utilizza il tuo indirizzo email aziendale" |
| Sells travel itself | A travel agency, a TMC or a booking platform: a competitor, or for an app that resells travel the Global Travel API, outside this ICP |
| Bound to another agency by a group tender | [HYPOTHESIS] The parent group awarded travel to an agency through a national or group tender that has not reopened |
| Wants software with no service | [HYPOTHESIS] The buyer asks for a free self-booking tool and no human support, the offer of Navan Business, free up to 300 employees |

## Bookings under one policy exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Nobody owns travel | [HYPOTHESIS] No office manager, travel manager or executive will set the policy and approvals | "Who decides today which flight and hotel a trip can book?" |
| Travel is all local | [HYPOTHESIS] Trips are by car within the region, with no flights, trains or hotels to book | "How many of your trips last month needed a flight, a train or a hotel?" |
| Happy with free self-booking | [HYPOTHESIS] The team already books alone on a free platform and never calls anyone | "When a trip went wrong last time, who did the traveller call?" |

## One programme across entities exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| A global contract just signed | [HYPOTHESIS] The group renewed a global TMC contract, with Amex GBT, CWT or BCD, for several years | "When does your current travel contract end, and who decides its renewal?" |
| Travel run country by country with no wish to unify | [HYPOTHESIS] Each country keeps its own agency and nobody at group level owns travel cost | "Who at group level sees the travel cost of every country?" |
| A country BizAway does not serve | [HYPOTHESIS] Most travellers sit in a market with no BizAway team or support language | "Where are most of your travellers based?" |

## Groups and missions exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| One event a year | [HYPOTHESIS] The team or organisation travels as a group once a year, the work of an events agency | "How many trips does the team or the mission staff make in a season?" |
| Travel paid by someone else | [HYPOTHESIS] A league, a sponsor or a donor books and pays the trips | "Who books and pays your away trips or missions today?" |
| Destinations outside the inventory | [HYPOTHESIS] Missions go where scheduled carriers and booking inventory do not reach | "Which destinations did your teams travel to this year?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
