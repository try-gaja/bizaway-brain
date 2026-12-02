---
status: emergent
scope: company
description: "BizAway voice evidence from 14 public sources"
last-reviewed: 2026-11-26
tags: [research, onboarding]
related: []
---

# BizAway, voice from public sources

Fetched 2026-11-26, 14 sources. Site read as raw HTML with curl (Italian home, English home, about-us, blog, news, compiled stylesheet), the LinkedIn company page and founder profiles through Exa. Ad copy and tone notes are taken from [[05-projects/complete-your-brain/01-research/2026-11-26-bizaway-narrative.md]] and [[05-projects/complete-your-brain/01-research/2026-11-26-bizaway-company.md]] and were not fetched again. Playwright was not used.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md
- "Il tuo partner di viaggio, ovunque il lavoro ti porti" (H1, IT home) · said · https://www.bizaway.com/it/
- "Your travel partner, wherever business takes you" (H1, EN home) · said · https://www.bizaway.com/en/
- "Tutto il tuo viaggio, sempre a portata di mano" (second H1, mobile app block) against "Your whole trip, right in your pocket" · said · https://www.bizaway.com/it/ , https://www.bizaway.com/en/
- "Simplifying business travel" (H2 in the footer of every page, also the LinkedIn headline of Flavio Del Bianco and the company mission line) · said · https://www.bizaway.com/it/ , https://www.linkedin.com/in/flaviodelbianco
- "Un software da solo non può risolvere un volo cancellato alle 2 del mattino, le persone sì" (H2) against "Software alone can't fix a canceled flight at 2 AM, people can" · said · https://www.bizaway.com/it/ , https://www.bizaway.com/en/
- "Dietro ogni viaggio c'è un team che se ne occupa" against "Behind every trip, someone takes care of it" · said · https://www.bizaway.com/it/ , /en/
- "Oltre 2500 aziende viaggiano con noi nel mondo" against "Trusted by 2,500+ companies traveling worldwide" · said · https://www.bizaway.com/it/ , /en/
- "La piattaforma che semplifica la gestione dei viaggi di lavoro" · said · https://www.bizaway.com/it/
- "Il tuo partner ideale per i viaggi di lavoro" against "A trusted partner for global business travel" · said · https://www.bizaway.com/it/ , /en/
- "Scopri cosa può fare un vero partner di viaggio per la tua azienda" against "Everything you need to manage your business trips" · said · https://www.bizaway.com/it/ , /en/
- "Pensato per le persone che viaggiano per lavoro" (about-us H1) · said · https://www.bizaway.com/it/about-us
- "Volevamo creare un modo migliore per gestire i viaggi d'affari, uno che funzionasse davvero nella vita reale." (about-us quote) · said · https://www.bizaway.com/it/about-us
- Business travel moves fast. So do we. / We changed how we look. Not why we exist. / The same mission. The same expertise. The same commitment: Simplifying business travel. (LinkedIn post announcing the new website, 2026-06-15; hashtags #biztravel #neverstop #evolving) · said · https://www.linkedin.com/posts/bizaway_biztravel-neverstop-evolving-activity-7472289050943578112-KgQe
- Meta ad hooks already read (narrative file): "Viaggi business senza pensieri", "Tariffe migliori. Subito.", "Business Travel Sostenibile", "BizAway digitaliza la gestión de tus viajes de empresa: paga solo por lo que reservas y controla cada gasto al instante" · said · narrative file, https://www.facebook.com/ads/library/?q=bizaway
- LinkedIn ad headline already read (narrative file): "Centralize travel, expenses, and policies in one corporate..." · said · narrative file, LinkedIn Ad Library
- Meta description IT: "BizAway è la piattaforma di business travel scelta da oltre 2.500 aziende nel mondo. Centralizza prenotazioni, travel policy e gestione delle spese in un unico strumento, con tecnologia intelligente e supporto umano disponibile 24/7." · said · https://www.bizaway.com/it/
- Page title IT: "Piattaforma per la gestione dei viaggi aziendali con supporto umano 24/7 | BizAway"; EN: "Corporate travel management platform & 24/7 support | BizAway" · said · https://www.bizaway.com/it/ , /en/

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Palette counted from the compiled stylesheet https://cdn.prod.website-files.com/69e5de1a79f2fdb689c1d01c/css/bizaway.webflow.shared.1ebd18d3f.min.css (535,692 characters, fetched with curl on 2026-11-26, hex values lowercased and counted, `#fff` counted as 58 and kept apart from `white` keyword uses). Names are the site's own swatch variables.

| Hex | Count | Swatch variable | Observed role |
|---|---|---|---|
| #fbfbfb | 88 | neutral-50 | backgrounds, input fill |
| #b2b5be | 72 | none | greyed text and borders |
| #2c2757 | 72 | none (near `purple` #2b265b) | dark navy, text and dark sections |
| #46d28c | 60 | green | brand green, primary button fill |
| #fff | 58 | white | |
| #068cc1 | 43 | blue | brand blue, gradient with the green |
| #2b265b | 26 | purple | button text, links |
| #e9fbfc | 20 | mint | light tint background |
| #d9d9d9 | 16 | neutral-300 | |
| #3660ac | 14 | blue-card | |
| #221e48 | 10 | primary-dark | body text |
| #00bcd6 | 5 | none | rich-text link colour |
| #38b476 | 5 | green-200 | darker green state |
| #5ce2eb | 4 | ice-strong | |
| #b7f2f6 | 1 | ice | |

- The brand pair repeats as a gradient: `linear-gradient(45deg,#068cc1,#46d28c)` and `linear-gradient(90deg,#46d28c,#068cc1)` appear in every rich-text emphasis variant, about 20 times across the legal and resources rich-text classes · observed · same stylesheet
- Swatch variables read from the stylesheet: primary-dark #221e48, secondary-dark #4e4b6d, purple #2b265b, purple-100 #40388d, purple-200 #3b2ebd, text-accent #2e2494, green #46d28c, green-100 #00cf84, green-200 #38b476, blue #068cc1, blue-card #3660ac, mint #e9fbfc, ice #b7f2f6, ice-strong #5ce2eb, warning #eaaa15, error #ff7373 · observed · same stylesheet
- Logo cyan #1DB8D3 (circle behind the mark) and white wordmark and glyph, viewBox 0 0 499 119, inlined as SVG in `nav-logo` and `footer-logo` on every page; #1db8d3 appears 0 times in the compiled stylesheet · observed · https://www.bizaway.com/it/
- Logo file URLs: the wordmark is inline SVG with no file URL. Favicon and app icon PNGs (named "BizAway_Positive format (6) 2.png"): https://cdn.prod.website-files.com/69e5de1a79f2fdb689c1d01c/6a20d83858fef0a3a5106389_BizAway_Positive%20format%20(6)%202.png (32px), `...6a20d838991d815dafb45387_...` (48px), `...6a20d8386387a56c74d1416f_...` (192px), `...6a20d8388bc243ffc1c14879_...` (512px), `...6a20d8382b697d55ee615e17_...` (180px apple-touch) · observed · https://www.bizaway.com/it/
- Typefaces, read from the stylesheet variables and `@font-face` rules: primary `--_typography---font--primary-family: "Google Sans", Arial, sans-serif`, self-hosted woff2 at weights 400, 500, 600, 700; secondary `--_typography---font--secondary-font: Poppins, "Trebuchet MS", sans-serif`, self-hosted woff2 at weights 300, 500, 600, 700. Weight tokens: regular 400, medium 500, semi-bold 600, bold 700. Usage count in rules: secondary font variable 74, text-style font variable 40, primary font variable 23 · observed · same stylesheet
- Font loader: the page head runs `WebFont.load({google:{families:["Inter:300,400,500,600,700"]}})` (Webflow's default loader), but the stylesheet contains 0 uses of Inter, so Inter is loaded and not used. Arabic faces (Noto Sans Arabic, IBM Plex Sans Arabic, Tajawal) are declared for `ar` locales only · observed · https://www.bizaway.com/it/
- Design system: custom Webflow variable system (`_default---swatch`, `_typography`, `_spacing`), no public UI kit defaults found; the scraper reads `framework: custom` · observed · same stylesheet, Firecrawl branding on https://www.bizaway.com/it/
- Firecrawl branding cross-check, kept as returned: colorScheme light; primary #1DB8D3, secondary #E9FBFC, accent #1DB8D3, background #FFFFFF, textPrimary #221E48, link #2B265B; fonts Google Sans (body), Poppins (heading); h1 52px, h2 48px, body 14px; border radius 12px; buttonPrimary background #46D28C, text #2B265B, radius 0px; buttonSecondary transparent, white text and border, radius 40px; input background #FBFBFB, radius 16px; confidence overall 0.57, colors 0.81, buttons 0.33 · observed · Firecrawl scrape, https://www.bizaway.com/it/
- The 2026-06-15 post says the redesign changed "a fresher shade of blue" · said · https://www.linkedin.com/posts/bizaway_biztravel-neverstop-evolving-activity-7472289050943578112-KgQe
- Press kit or brand page: the routes /press (302 to /en/press, 404), /en/press-kit (404), /brand (302 to /en/brand, 404) fail; /it/press redirects to /it/news, which is the news list; the sitemap has no URL containing press, brand, media or kit; the footer carries no press-kit link. No downloads were made · observed · https://www.bizaway.com/sitemap.xml , https://www.bizaway.com/it/

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

Company page posts on LinkedIn, original posts only (resharing is separate), 2026-05-27 to 2026-11-17, 17 posts found through search, dated and counted by subject. The set is what the index returned and is not a full feed.

- P1, the problem the buyer lives with: 7 posts. "When a business trip goes off plan, travel managers shouldn't have to become the emergency help desk." (2026-11-06); "A better business travel experience starts with a policy that's easy to follow." (2026-11-17); "When requests, approvals and trip details live across different tools, staying on top of travel becomes a job of its own." (2026-10-27); "Having everything in one place makes getting ready for a business trip a little easier." (2026-10-07); "Different offices, currencies and entities can turn travel invoicing into a puzzle with too many pieces to put together." (2026-10-02); "When trip details, policies and approvals are spread across different places, it's harder to stay in control." (2026-09-08); "Bringing everything together with BizAway makes it easier to see what needs your attention..." (2026-08-28) · said · https://www.linkedin.com/posts/bizaway_when-a-business-trip-goes-off-plan-travel-activity-7524409614067548160-fWuU and the posts named
- P2, the offer: 4 posts. CO2 sorting and filtering in flight booking (2026-11-12, "More conscious business travel starts with better-informed choices"); "We're not just applying AI to business travel. We're building it into the core of how travel works." (2026-09-18, AI Summit Barcelona); "AI is changing business travel. And we have a few things to say about it" (2026-09-02); new website launch (2026-06-15) · said · https://www.linkedin.com/posts/bizaway_more-conscious-business-travel-starts-with-activity-7526582799240200192-miem
- P3, the people building the company: 6 posts. SDR Open Day in Barcelona, 2026-11-18 (post 2026-11-10); "5 consecutive years among Italy's fastest-growing companies" (2026-11-04, Campioni della Crescita, 1st in Tourism, 13th overall); Emirates Italy Awards 2026, best partner in Travel Management (2026-09-28); Uniglobe Alliance Travel acquisition (2026-07-16); Air Canada Gold Partner (2026-07-10); "We're excited to officially welcome Tyler Foster as our new Chief Product & Technology Officer" (2026-05-27) · said · https://www.linkedin.com/posts/bizaway_5-consecutive-years-among-italys-fastest-growing-activity-7523701113234112512-VHnZ and the posts named
- The company page also reshares: FutureTravel Summit speaker announcement for Luca Carlucci (2026-10-15), Nord Est Economia on Carlucci's 50% growth forecast (2026-08-19), SavingBees.org on sustainability (2026-10-01), Luca Carlucci's "See you at Arabian Travel Market in Dubai" (2026-09-09) · observed · https://www.linkedin.com/posts/bizaway_activity-7516460001146818560-z1QI and the others
- The company page writes its own posts, and also reshares founders and third parties. Its P1 posts all follow one shape: a scattered-tools sentence, then "BizAway brings them into one place", then a link with an arrow or pointing emoji · observed · same posts
- Blog topics (IT), the subjects the company writes about at length: complete guides on travel policy 2026, travel risk management policy 2026, business travel 2026, the Travel Manager role 2026, "Come una travel management company semplifica i tuoi viaggi di lavoro", train strike list for Europe 2026, apps and software for corporate travel 2026; and product notes on the carriage class policy, flight changes in the platform, travel insurance, the Conditional Approval Workflow, the BizAway Wallet · said · https://www.bizaway.com/it/blog , https://www.bizaway.com/en/blog
- News (IT), the announcements: ÖBB on BizAway, Uniglobe Alliance Travel (effective 2026-07-01), Bizzy AI assistant, 35M investment with Mayfair Equity Partner, Aervio acquisition, NGO travel, Next Generation Travel, ISO 27001, Series A 10M, B Corp · said · https://www.bizaway.com/it/news

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md, Founder viewpoints
- Luca Carlucci, CEO, posts as himself on the market and the strategy: "European business travel is consolidating. The interesting question is not who's buying, but rather what kind of company gets built in the process." (2026-07-17, with the line "The company that wins this market is the one that refuses to make clients choose" and "companies don't integrate, people do"); "See you at Arabian Travel Market in Dubai next week!" (2026-09-09, hashtags #biztravel #neverstop #going); an image post on 2026-09-21 with 117 reactions and no text indexed. Speaker at FutureTravel Summit Barcelona, 2026-10-29, panel "Where Do We Grow From Here? Rethinking Success for the Next Decade." He comments on partner posts, for example BBVA Spark's 10M financing (2026-09-10) · said · https://www.linkedin.com/posts/carlucciluca_netherlands-biztravel-neverstop-activity-7483854875882094592-isu1 , https://www.linkedin.com/posts/carlucciluca_biztravel-neverstop-going-activity-7503338630241939456-_sT2 , https://www.linkedin.com/posts/carlucciluca_activity-7507766746112724992-pJz_
- Flavio Del Bianco, COO since March 2026 (CPTO before): headline "Simplifying Business Travel @BizAway", about "Technology and travel lover. I build tech products." No post by him found in the index for 2026-05-20 to 2026-11-26. His profile text is in Italian · observed · https://www.linkedin.com/in/flaviodelbianco
- Luca Carlucci's profile: 18,055 followers; Flavio Del Bianco: 2,415 followers; company page: 69,855 followers (third-party aggregate) · reported · https://www.linkedin.com/in/carlucciluca , https://www.linkedin.com/company/bizaway/posts/
- Others who post about the company as employees: Paula Stcherbina (2026-05-21, "Very few times in 22 years of non-stop corporate work I have felt so genuinely proud of the company I work for as I do for BizAway"), an SDR (2026-07-01, "BizAway completely takes the headache out of business travel"), Enrico Martin (2026-06-26, a live webinar with CEO Luca C. and new CPTO Tyler Foster, "120 people in BCN + 300 online") · observed · https://www.linkedin.com/posts/paula-stcherbina_very-few-times-in-22-years-of-non-stop-corporate-activity-7463140676705177602-n0yg , https://www.linkedin.com/posts/nienke-fatehi-a4b0a1332_one-month-ago-i-joined-bizaway-today-i-activity-7478100770463088640-qSsA , https://www.linkedin.com/posts/enricomartin94_its-friday-lunchtime-so-i-hope-this-is-your-activity-7476228132820205569-af62
- Cadence of the company page, 17 original posts in 175 days (2026-05-27 to 2026-11-17): by month 2 in May to June (05-27, 06-15), 2 in July (07-10, 07-16), 1 in August (08-28), 4 in September (09-02, 09-08, 09-18, 09-28), 3 in October (10-02, 10-07, 10-27), 5 in November to the 17th (11-04, 11-06, 11-10, 11-12, 11-17); the pace has risen to one post every 2 to 3 days. Cadence of the founders: Luca Carlucci 3 posts indexed in the same window (07-17, 09-09, 09-21), about one a month and sporadic; Flavio Del Bianco none found. The index is partial, so these are minimums · observed · the URLs above

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md
- Calls to action on the site, by count on the Italian home: "Prenota una demo" 2, "Richiedi una demo" 2, "Scopri di più" 2, "Accedi" 2, "Prezzi" 1, "Clienti" 1; the same demo is asked under two verbs, "Prenota" and "Richiedi" · observed · https://www.bizaway.com/it/
- Calls to action on LinkedIn posts: an arrow or pointing emoji and a link, with the verb "Learn more", "Discover a simpler way to manage business travel", "Discover a more connected way to manage travel", "See how BizAway supports travelers and travel managers", "Read more here", "Apply now" for recruiting · observed · posts above
- Calls to action in ads (narrative file): "Consulta Telefónica Gratuita" 8, "Gratis Telefonisch Advies" 8, "Viaggi business senza pensieri" 8, "Vraag een demo aan" 1, "Consultazione Telefonica Gratuita" 1, free phone consultation as the giveaway · said · narrative file
- What is given away: blog guides and policy explainers (travel policy, travel risk management, travel manager role, strike lists), the annual impact report, GHG emissions report, trust centre, free phone consultation in ads · said · https://www.bizaway.com/it/blog , footer of https://www.bizaway.com/it/

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md
- Inside P1 the angles repeat as three: tools and approvals scattered across places (4 posts: 09-08, 10-27, 08-28, 10-07), invoicing across offices, currencies and entities (1: 10-02), the travel manager as emergency help desk (1: 11-06), a policy people actually follow (1: 11-17) · observed · posts above
- Inside P2: sustainability at booking (CO2 filter), AI built into the core of travel, the platform in one place (website) · observed · posts above
- Inside P3: recognition by partners and rankings (awards: 3), acquisitions and growth (1), hiring (2 including the Tyler Foster arrival) · observed · posts above

## Voice, do and do not (from the copy)
- Italian copy addresses the reader with "tu" and imperatives: "Gestisci", "Prenota e gestisci i tuoi viaggi di lavoro con tranquillità", "Definisci i tuoi limiti di spesa e le conformità una sola volta", "Automatizza il processo di approvazione", "Accedi a migliaia di voli", "Pianifica il tuo viaggio", "Scopri la nostra..."; the company speaks as "noi" ("Ci proponiamo come un partner, non solo come una piattaforma", "Siamo cresciuti con loro") · said · https://www.bizaway.com/it/ , https://www.bizaway.com/it/about-us
- English words kept inside Italian copy: Account Manager, Travel Manager, CFO & Procurement, travel policy, policy, low-cost, inventory ("Full inventory for every travel need" is an untranslated H2 on the IT home), Careers, Trust center, Marketplace, Global Travel API, Bizzy AI assistant, "Meet BizAway" (untranslated H2), "Simplifying business travel" (untranslated footer H2), "Footer" (a stray untranslated H2 label) · observed · https://www.bizaway.com/it/
- Words the company uses: partner, tranquillità, supporto umano, persone reali, controllo, flessibilità, "senza intoppi", "in un unico posto" and "in un'unica piattaforma" (the one-place idea repeats in P1 posts as "in one place"), "24/7", "vita reale" ("funzionasse davvero nella vita reale"), proattività, affidabilità, gentilezza (the three values) · said · https://www.bizaway.com/it/about-us
- Words it sets itself against: chatbot ("Dietro la chat non c'è un chatbot: c'è una persona reale che legge la tua richiesta e risolve il problema entro 3-4 minuti", a client quote), "software da solo", fragmented tools, manual processes, traditional agencies ("quando i viaggi d'affari erano ancora gestiti tramite strumenti frammentati, processi manuali e agenzie tradizionali"), and in the CEO's post "mega-TMCs that treat them as account numbers" · said · https://www.bizaway.com/it/ , https://www.bizaway.com/it/about-us , https://www.linkedin.com/posts/carlucciluca_netherlands-biztravel-neverstop-activity-7483854875882094592-isu1
- Terms for the offer vary: "piattaforma", "partner di viaggio", "business travel", "viaggi di lavoro" and "viaggi d'affari" are used on the same page; the English company page uses "business travel" and "corporate travel" · observed · https://www.bizaway.com/it/about-us , https://www.bizaway.com/it/
- Sentence shape in English LinkedIn posts: a general statement about a pain in one sentence, one sentence on what BizAway does, a short contrast pair ("More choice for travelers. More control for travel managers."), an arrow link; emoji sparing (one at the start or the end), hashtags only on founder and event posts (#biztravel #neverstop #growing #going #evolving) · observed · posts above
- The Italian home's second-person register is warm and short, and benefit lines carry numbers: "1,4 M", "900+", "25+", "300+", "riducendo i costi di viaggio in media del 25%", "entro 3-4 minuti" · observed · https://www.bizaway.com/it/

## Outside the checklist
- Site language set: de, en, es, fr, it, nl, pt-pt, each with its own blog and news; the Italian site is the home market but the English page is the one the LinkedIn company posts follow · observed · https://www.bizaway.com/sitemap.xml · none
- Product names with their own pages: Bizzy (AI assistant), BizzyFlex, BizzyPay, BizAway Sports, mobile app, Global Travel API, app integrations, travel risk management, humanitarian travel (NGO), impact and sustainability · said · https://www.bizaway.com/it/ · company, narrative
- The site's resources directory holds articles (10 top online travel agencies 2025, 20 business travel tips, 5 business hotels recommended by BizAway, 5 green tips for a sustainable business trip) in five locales · said · https://www.bizaway.com/sitemap.xml · funnel
- Legal and policy documents linked in the footer: Codice Etico, Organisation Management and Control Model, Gender equality, Information security policy, Whistleblowing, Annual impact report, GHG Emissions Report · observed · https://www.bizaway.com/it/ · company
- About-us leadership list names eight leaders: Luca Carlucci, Flavio Del Bianco, Antonio Carlucci, Luis Vazquez Espiga, Tyler Foster, Giovanni Bernardi, Alice Brancaleoni, Paula Stcherbina; offices Spilimbergo, Barcellona, Milano, Vigo, Padova, Tirana, Dubai, Scutari · said · https://www.bizaway.com/it/about-us · company
- Company page figures as reported by a third-party aggregator: 341 employees, 69,855 followers, annual revenue USD 63M · reported · https://www.linkedin.com/company/bizaway/posts/ · none
- Press and CEO statements: "L'azienda nata a Spilimbergo fatturerà circa 250 milioni nel 2026" (volume, reshared) · reported · https://www.linkedin.com/posts/bizaway_activity-7495771455398424576-TfXr · company
- Luca Carlucci's "newest project, travel.tech" about AI agents, as written by the event organiser · reported · https://www.linkedin.com/posts/futuretravel_futuretravelsummit-businesstravel-traveltech-activity-7516402651278778368-CrQI · none
- The site head loads Cookiebot and Microsoft Clarity (analytics script `clarity_script-9.5.1.js`) · observed · https://www.bizaway.com/it/ · none

Not found: a press kit, brand site or brand guidelines document; a logo file URL for the full wordmark (inline SVG only); founders' post cadence beyond three Luca Carlucci posts and none by Flavio Del Bianco (the profile feeds are behind LinkedIn's login); the company page's post-by-post feed before 2026-05-27; the contents of the three target brand-guideline fields that are not visible on a site (voice words the company forbids by rule); the Instagram and YouTube channels were not read.

## Conflicts
- Brand colour: the logo, favicon and the scraper's branding read give the primary as #1DB8D3 ("primary" and "accent" in the Firecrawl output, confidence 0.81 for colours) against the compiled stylesheet, where #1db8d3 appears 0 times and the repeating colours are #2c2757 (72), #46d28c (60), #068cc1 (43). The files win: the site is navy, green and blue, and the cyan lives in the logo mark and the icon · https://www.bizaway.com/it/ against the stylesheet cited above
- Typeface: the font loader in the head says "Inter:300,400,500,600,700" (https://www.bizaway.com/it/) against the stylesheet's "Google Sans" and "Poppins" with 0 uses of Inter. The stylesheet is what renders
- Number of client companies in the company's own words: "Oltre 2500 aziende" (https://www.bizaway.com/it/) against "trusted by over 2,000 companies worldwide" (https://www.linkedin.com/company/bizaway/posts/, About) against "over 3,000 corporate clients" (FutureTravel's speaker text, https://www.linkedin.com/posts/futuretravel_futuretravelsummit-businesstravel-traveltech-activity-7516402651278778368-CrQI)
- Founder role: Flavio Del Bianco is "CoFounder - Chief Operating Officer" on his profile and the site; the 2026-09-18 AI Summit post names "our CPTO Tyler Foster" (consistent), and the co-founders named by a Vestor Raise post are "Luca Carlucci and Davide DAtri" against the site's founders list (https://www.linkedin.com/posts/vestorraise_vestorraise-bizaway-spaintech-activity-7515772667581579267-Xsb1 against https://www.bizaway.com/it/about-us)
- Employees: "450+" (https://www.bizaway.com/it/about-us) against 341 (LinkedIn aggregate, https://www.linkedin.com/company/bizaway/posts/)

## Sources

| Source | Tool | Calls |
|---|---|---|
| Italian and English home, about-us, blog (it, en), news, sitemap, press-route probes | curl | 12 |
| Compiled stylesheet bizaway.webflow.shared.1ebd18d3f.min.css | curl | 1 |
| Branding cross-check on the Italian home | Firecrawl scrape | 1 |
| LinkedIn company page, Luca Carlucci and Flavio Del Bianco profiles | Exa fetch | 1 |
| LinkedIn company posts and founder posts | Exa search (advanced) | 2 |
| Ad copy and tone notes | read from the narrative and company files | 0 |
