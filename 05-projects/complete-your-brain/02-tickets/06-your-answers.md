---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Are travel in pieces, one place, and the people building BizAway the three subjects to be known for?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Are #46D28C the brand green and #068CC1 the brand blue, as the stylesheet uses them?

### [[01-foundations/04-narrative/uvp.md]]

- [ ] Is 'Il tuo partner di viaggio, ovunque il lavoro ti porti' the line buyers should repeat?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the 25% saving measured against the market price, and over which period?
- [ ] Does TED answer on working days, with the 24/7 line for emergencies only?

### [[01-foundations/04-narrative/positioning.md]]

- [ ] Do your buyers compare you first with their agency, or with Perk and Navan?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you re-price a prospect's last quarter of trips for free, before a contract?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are Italy about 35% and Spain 25 to 28% of your customers, as the CEO said in 2025-09?
- [ ] Is 50 to 500 employees where most Advanced customers sit?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Should an assistant's job ad listing travel bookings weigh most in a fit score?

### [[01-foundations/02-audience/02-segments/03-groups-and-missions.md]]

- [ ] Is there a federation or an NGO customer we can name on this page?

### [[02-wiki/01-product-marketing/01-context/02-personas/travel-manager/profile.md]]

- [ ] The travel manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/cfo/profile.md]]

- [ ] The CFO is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/frequent-traveller/profile.md]]

- [ ] The frequent business traveller is our reading of who buys: is it right, and what would you change?

### [[01-foundations/02-audience/03-archetypes/buying-committee.md]]

- [ ] Is the HR director a buyer you meet often enough to write a fourth persona?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Did Aervio, the Spanish TMC, join BizAway in April 2026?

### [[01-foundations/01-identity/identity.md]]

- [ ] Do 2,500+ companies book with BizAway today, as the home page says, against 2,000+ on other pages?
- [ ] Is 450+ people the team today, as the About page says?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the Advanced plan 5 EUR per booking, as the English pricing page describes it?
- [ ] Does BizzyFlex cost 12% of the booking, and not the 10% one FAQ answer gives?
- [ ] Is an implementation fee charged to a complex organisation, and how much?

### [[01-foundations/01-identity/category.md]]

- [ ] Do your buyers file BizAway as a travel management company, a TMC?

### Competitors

- [ ] Perk, Navan and Egencia are your three competitors: should we research others by name, Uvet or Cisalpina Tours?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
