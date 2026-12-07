# Past verdicts: every niche already judged, and what the finalists look like

Use this before researching a niche: if it is listed, start from its verdict and reopen only on the stated trigger.
Use the finalist summaries to calibrate how much evidence a new verdict needs.

Recheck after: facts here go stale (verdicts made 2026-11-04 or 2026-11-05, prices and counts read on the judged date unless marked (U)). Recheck anything older than 6 months before relying on it in a verdict.

Verdict meanings: **kill** = do not research again unless the reopen trigger fires. **park** = weak or missing
evidence, not disproven. **finalist** = passed to a deep dive. "Fold" means kept only as a module of a finalist.
Some verdicts rest on founder constraints at the time (no stored client tax documents, no design-partner shop,
small cash budget). Recheck those against the current founder profile.

Sources: research/candidates-round1.md (R1), candidates-round1b.md (R1b), kalshi-platform-facts.md (KPF),
reachable-buyers.md (RB), vertical-penetration.md (VP), niches/*/pain-points.md, competitors.md and red-team.md. G5 = reachable buyers at least 10x the customers needed for $10k MRR.

## 1. Verdict table

| Niche | Judged | Verdict | Deciding evidence | What would reopen it |
|---|---|---|---|---|
| Kalshi tax and P&L tool (consumer, $29 to $49 per tax year) | 2026-11-04 (R1 deep dive), killed 2026-11-05 (KPF) | Kill | ContractTax does the spec free in the browser (Pro $19/mo, https://www.contracttax.com/pricing). BetTax Pro $29.99 one-time. DTax $49/yr takes Kalshi CSVs. Kalshi Developer Agreement v1.1 bars third parties using members' API data. A $20 chat plan with code execution is a substitute users already recommend. G5 unproven on reach: Kalshi Discord 42,368 vs 24,490 to 41,380 needed | A CPA-facing workpaper product (multi-client, year-end marks with reversal, reconciliation to Kalshi's P&L, CSV only) priced against DTax's $499 CPA tier, after evidence preparers want it. Or Kalshi grants `read::compliance_partner` access |
| Document-gather portal for small tax firms (stores client documents) | 2026-11-04 (R1), recosted 2026-11-05 | Kill as specified | Strongest willingness to pay of round 1 (Truss $5k, TaxDome about $1k/user). But storing W-2s and SSNs makes the vendor a Safeguards Rule service provider and an IRC 7216 preparer: about $5,800 to $10,000 year-1 cash, $21k to $70k with SOC 2. A firm picked a $5k known vendor over a startup that "didn't feel ready" | Founder can fund year-1 security and insurance, and buyers accept a new vendor's security review. Otherwise see the tax-firm finalist |
| Tax-season intake for preparers under 150 clients ($149 season pass) | 2026-11-05 (R1b, 14/20) | Kill as specified, superseded | Passes G5 (131,886 preparers doing 101 to 250 returns, 16x). Holds tax documents, same cost as above. Firms stop changing tools by mid-January | Same as the portal row |
| Bare-bones due-date tracker for tax firms | 2026-11-04 (R1) | Kill | TaxFlow sells exactly this at $19/mo, and a commenter said so. Huskey $10/mo | Only as a feature of a larger tax-firm product |
| Lightspeed-only service-desk add-on for bike shops, $29/mo | 2026-11-04 (R1), G5 2026-11-05 (RB) | Kill as specified, merged into bike finalist | Needs 3,450 Lightspeed shops. Lightspeed's "1 in 2 US bike retailers" claim gives 1,850 to 4,330 across both series. The $89 to $289 prices are X-Series, the MVP targeted R-Series (audit C5) | Price at $79+ (127 customers, passes on mid and high counts), or a counted X-Series share |
| Full bike-shop POS or shop management system | 2026-11-04 (R1) | Kill | r/BikeMechanics mod thread rejects anyone "Trying to sell" (108 points). Switching cost is a decade of history. "My shop recently lost over $50k in a breach" | None expected |
| Bike shop service desk, any POS (tickets, status texts, booking) | 2026-11-05 (R1b 15/20, VP 14/26, deep dive, red team) | Kill | Red team 44/100 on strong evidence, fails reachable buyers, revenue ceiling and cash screens. A new repair app appears about weekly ("We get a new one each week"). Ikeono and Velobench ($40, built in a working shop) are cheap and liked. r/BikeMechanics rejects sellers and AI-built tools. Per-shop 10DLC texting registration about $19.50 plus $1.50 to $10 a month and 2 to 4 weeks. No reference shop, and nearby shops compete with the founder's employer. E-bike, rental, ski, mobile mechanic and no-POS slices each fail G5 or have no count. See section 2.1 and research/niches/bike-shop-service-desk/red-team.md | Free open-source "link-first" desk (status, approval and abandoned-bike links the shop texts from its own phone, no 10DLC, no customer data hosted) scores 42, test only: mods approve first, then 25 shop sign-ups and 5 written offers of $25+/mo within about 3 months |
| Bike and e-bike rental booking with waivers | 2026-11-04 (R1 drop), 2026-11-05 (R1b 11/20, RB) | Kill, fold into bike desk | G5 fail: 3,342 US recreational goods rental offices of all kinds vs 6,900 needed at $29/mo for 6 months. Crowded (Booqable, Hubtiger Rental $42 to $315, FareHarbor, Rentle). Cheapest competitor is a generic form | Only as a $15/mo module of the bike desk |
| E-bike service kit for shops (policy, parts, diagnostics) | 2026-11-04 (R1) | Park, content first | Real pain (129-point policy thread) but no software spend seen anywhere | A paid tool or paid content in the space |
| NJ e-bike registration helper | 2026-11-05 (audit, RB) | Kill as paid, free tool or content only | Seller duty is only to "make the applicable registration forms available". 65 to 153 NJ bike shops (estimate) fails G5 at any price under about $400/mo. NJ e-bike sales reportedly down 20% to 90% (U) | A new state rule that gives sellers a recurring duty |
| Mobile mechanic voice-note job logging | 2026-11-04 (R1) | Kill | One anecdote. At least 8 voice-to-invoice apps for trades (U) | None expected |
| Bank statement PDF to CSV converter | 2026-11-04 (R1), 2026-11-05 (R1b) | Kill | Market shrinking: bankstatementconverter.com new subscribers 191 (Jan 2026) to 45 (Aug 2026), revenue -24%, founder names AI chatbots (self-reported). 21 of 42 cancels were "for a one-off job". DocuClipper reviewer: "Honestly ai does it all for free" | None expected. A one-off tax-time CSV export can be a feature elsewhere |
| Shopify to QuickBooks sync | 2026-11-05 (R1b) | Kill | A2X 4.9 from 360 at $29. Intuit has its own free connector. The pain is accounting correctness, hardest to get right in a small MVP | None expected |
| Review requests by text for local services | 2026-11-05 (R1b) | Kill | Crowded, Jobber and Podium bundle it, needs carrier registration | None expected |
| Uncategorized-transaction chasing for bookkeepers | 2026-11-05 (R1b) | Kill | A feature: TaxDome bundles it, Financial Cents add-on $5/client, Uncat $9/client | None expected |
| Payment reminders for QuickBooks/Xero invoices | 2026-11-05 (R1b) | Kill | Chaser 5.0 from 374 on the Xero store. No unhappy incumbent | Incumbent turns bad |
| Shopify appointment and event booking | 2026-11-05 (R1b) | Kill | Many apps, buyers not one vertical (BTA 4.7 from 421, Sesami 4.6 from 264) | None expected |
| Field service CRM, gym booking, youth sports registration, small landlord bookkeeping, trades invoicing, receipt capture for Xero, Wave refugees | 2026-11-05 (R1b round 2) | Kill | Hate is real but incumbents are large and funded, low reviews are often about payment holds a new SaaS cannot fix, no channel to 10 paying buyers. Dext 4.8 from 1,119 | A narrow vertical slice with its own channel |
| Small landlord Schedule E tracker, notary e-journal, reseller profit tracker | 2026-11-04 (R1) | Kill | Builders outnumber buyers: removed "I built" posts dominate the subreddits | None expected |
| Investment club accounting | 2026-11-04 (R1) | Kill | No user pain found. myICLUB, Bivio exist | None expected |
| Amazon book flipping tracker, service-ops Notion template as SaaS | 2026-11-05 (R1b) | Kill | One Gumroad listing each ($170, 68 ratings. $129, 119 ratings), thin | More than one paid listing |
| Monthly board-oversight review for small nonprofits | 2026-11-04 (R1) | Park | Two threads (39 and 23 comments), nobody mentions paying for software, a commenter says the bookkeeper should do it. G5 passes on count (1.54M 501(c)(3), U), reach weak | Evidence of paid demand |
| Volunteer treasurer bookkeeping (PTO, boosters, scouts) | 2026-11-04 (R1) | Park | No Reddit hits. MoneyMinder $299/yr. Officers rotate yearly. G5 14x on count (U), reach weak | A channel that reaches treasurers each year |
| Invoice-chasing drafts for small contractors | 2026-11-04 (R1) | Park | One comment. Competitors never checked. G5 171x on count, reach weak (cold outreach) | A competitor check and buyer evidence |
| Small tax and bookkeeping firm tools (no stored tax data) | 2026-11-05 (VP 20/26, deep dive, red team) | Kill, all three wedges | Red team: prospect intake 39/100 (Anchor $0, Financial Cents Solo $19 includes proposals, letters, e-sign, payments), status tracker 43 (free sheets, $0 to $19 tools), Stripe reconciler 38 (pain peaked May 2026, TaxDome's QuickBooks sync books fees). The premise fails: under 26 CFR 301.7216-1(b)(3) a client name, an e-file accept or reject, and prospect data count as tax return information, so any hosted intake or status board holds it. r/taxpros needs tax-pro flair, 10 of 11 builder posts scored 0. See section 2.2 and research/niches/tax-firm-tools/red-team.md | Prospect intake only: May to October 2027, at least 5 of 10 TaxDome firms say why Anchor and Financial Cents fail them and at least 3 prepay $49 |
| W-2 code TT (qualified overtime) and TP (tips) tools | 2026-11-05 (deep dive, red team) | Validate first | Red team 51/100, defensibility 5/12, fails F1: at $99 about 1,212 buyers a year needed, three W-2 seasons left (deduction ends after tax year 2028). r/Payroll, r/Bookkeeping and QuickBooks Community ban self-promotion. No daily overtime in some founder-local states removes the top pain. Many regular-rate errors fall under the IRS $100 de minimis safe harbor. Tie-Out Press lists California daily overtime and tip credit in a $49 to $399 kit. Legal risk low: Rev. Proc. 2009-11 keeps W-2 preparers outside IRC 6694 absent willful or reckless conduct, IRC 7216 covers income tax returns not W-2s, browser-only means no Safeguards duty. See section 2.3 and research/niches/w2-tips-overtime/red-team.md | Test passes: 3 real anonymized payroll exports with hard cases from 3 firms within 3 weeks, then 5 commitments or refundable prepayments at $79+ within the following 10 days. If it passes, the follow-on that outlasts 2028 is an FLSA regular-rate audit |
| Music stores with rental and repair desks | 2026-11-05 (VP 15/26) | Finalist, low confidence, no deep dive yet | Structure only: school rental billing is recurring, AIM sells repair ($445) and rental ($745) modules (U), NAMM reaches most stores, 3,690 retailers. No user voice collected | Replaced by climbing gyms if the music user-voice pass finds nothing |
| Gyms and climbing walls | 2026-11-05 (VP 16/26) | Park | Gym booking crowded, PushPress gives software away against 4.99% card fees. Climbing: 875+ gyms (U), Rock Gym Pro dominant, no complaints found | Climbing user voice shows fatigue with Rock Gym Pro |
| Independent financial advisors | 2026-11-05 (VP 15/26) | Kill | CRM adoption "nearly 90%" (Kitces, U), no money flow, compliance-heavy | None expected |
| Independent insurance agencies | 2026-11-05 (VP 14/26) | Kill | AMS 82% (2016, U), carriers bill premiums | None expected |
| Phone and electronics repair | 2026-11-05 (VP 12/26) | Kill | Vertical incumbents own POS and payments (RepairDesk $99 to $149 + 2.4% to 2.6%), no channel | None expected |
| Student and Greek chapter finance | 2026-11-05 (VP 12/26) | Kill for now | Sold to about 70 fraternity and 26 sorority HQs, officers turn over yearly, campus club money sits with the school | An HQ-level buyer contact |
| Churches and small nonprofits (management, giving) | 2026-11-05 (VP 11/26) | Kill | 89% use church software, 91% online giving (Pushpay vendor survey, U). Planning Center free core | None expected |
| Small engine and outdoor power repair | 2026-11-05 (VP 10/26) | Park as bike-desk expansion | Same intake and ticket workflow, 2,004 repair plus 3,774 dealer establishments, no prices found | Bike desk ships and works |
| Auto detailing | 2026-11-05 (VP 10/26) | Kill | 12 "software" posts in r/AutoDetailing, all builders, all score 0 or 1 | None expected |
| Appliance repair | 2026-11-05 (VP 9/26) | Kill | Horizontal field service tools cover it | None expected |
| Marinas | 2026-11-05 (VP 9/26) | Kill | Dockwa "nearly 4,000 marinas" vs 4,020 employer marinas | None expected |
| Rental outfitters, e-bike-only dealers, ski and board shops | 2026-11-05 (VP) | Fold into bike cluster | Rental fails G5 alone. E-bike-only about 18% of 8,659 shops. Ski shops uncounted, no complaints collected | n/a |

Count sources: Bike Shop List 8,659 US shops (https://bicycleretailer.com/opinion-analysis/2026/03/09/vosper-who%E2%80%99s-1-dealers-probably-not-who-you-think),
BLS QCEW 2024 (https://data.bls.gov/cew/data/api/2024/a/industry/), IRS preparer volume bands PY2013
(https://www.irs.gov/pub/irs-soi/13resconreturnprepar.pdf), Kalshi Discord via discord.com/api/v10/invites/kalshi
(all checked 2026-11-05).

### Calibration lessons from these verdicts

- All three round 1 top candidates tripped or nearly tripped a gate once run through them (audit-wave1.md). Score
  sell-now only after gates G2 to G5.
- The top round 1 pick died on facts found in one day: a free competitor, platform API terms, and a chat-plan
  substitute. Check all three before any deep dive.
- Build-time claims of "2 to 4 weeks" were wrong for portals and integrations (audit C11).
- Vendor claims (Hubtiger 2000+ shops, TaxDome 15,000+ firms, Lightspeed "1 in 2") must stay labeled vendor and never
  set G5 alone.
- Counting removed "I built" posts per subreddit is a fast saturation kill (notary, landlord, flipping, detailing).

## 2. Finalist summaries

### 2.1 Bike shop service desk (bike, e-bike, rental, ski cluster)

Sources: research/niches/bike-shop-service-desk/pain-points.md and competitors.md (checked 2026-11-05).
Evidence base: 119 hand-coded r/BikeMechanics threads (2024-01 to 2026-11), 18 customer threads, 26 Shopify repair
app reviews, BRAIN owner panels.

G5: at $39/mo needs 2,570 reachable shops. 3,700 to 6,740 independent shops (14x to 26x on total), but counted reach
is NBDA's about 800 retailers (0.3x). Borderline (RB). At $100/mo it passes against 8,659 (VP).

Top pains (score = frequency x intensity x willingness to pay, max 125):

| Rank | Pain | Threads | Score | Paid today |
|---|---|---|---|---|
| 1 | POS cost, lock-in, losing service history on switch | 12 + 5 low-star reviews | 100 | Lightspeed $89 to $289/mo, WorkMate $90 to $150 |
| 2 | "Is it ready" calls, no status updates, approvals stuck | 8 + 2 customer | 80 | Ikeono $49 to $159, Hubtiger $52 to $125 |
| 3 | Parts backorders, special orders not tracked or not picked up | 13 + 2, plus 3 reviews | 80 | ShopTech $299, WorkMate Standard $120 |
| 4 | Booking backlog, overbooking, no-shows | 11 + 1 | 64 | Ikeono Premium $159, Velobench |
| 5 | Intake, estimates, approvals done badly | 11 | 36 | Bundled in Hubtiger, Velobench |
| 6 | Abandoned bikes and storage | 8 | 36 | Texts via Ikeono |

Loud but unpaid: e-bike policy (16 threads, score 25), mechanic pay and burnout (17 threads, not software).

Competitors:
- Strengths: Ikeono is cheap and liked ($49 to $159, unlimited texts, 4.8 from 122 Apple ratings, "We have had this
  program for 7 years and it is invaluable"). Velobench does booking, intake, waivers and SMS for R-Series at $40.
  Lightspeed holds 6 of 9 BRAIN October 2026 panel shops ("the functionality makes it worth the price").
- Weaknesses: WorkMate (Shopify's chosen partner) is the most criticized product (silent inventory corruption, a
  $25,000 consulting quote). Every tool but Ikeono caps texts. Ikeono has no X-Series work-order automation,
  Velobench is R-Series only, Ascend shops have almost no add-on, Shopify's free migration excludes work-order history.
- Crowding: 18 Shopify repair-ticket apps, 14 launched since 2025-01-01, 35 reviews between them. RepairRight's six
  five-star reviews look arranged.
- The $400/mo Lightspeed third-party processor fee is a 2023 legacy penalty. New shops since May 2023 cannot use another
  processor, so it locks shops in more than it pushes them out.
- All-in today: about $210 to $430 a month for POS plus desk plus texting plus booking, before card fees.

Wedges:
1. Service-order texting and booking for Lightspeed X-Series shops, $39/mo. Clearest gap at a primary page, but needs
   the X-Series API, partner terms unknown, X-Series share uncounted.
2. No-integration service desk for Ascend, Edge, Square and paper shops, $39/mo, unlimited techs, fair-use texts.
   Easiest to sell without integrations, most crowded, Trek may add texting to Ascend.
3. One-time Lightspeed-to-Shopify service history import, $299 to $499, browser-side, sold November to February.
   Smallest build, market size unknown, R-Series export format unchecked.

Channel warnings: r/BikeMechanics rejects sellers. Owners distrust AI-built tools with customer data. In-person
selling with references wins. Several experienced techs say appointments do not work for bike service, so booking
must support first-come queues.

### 2.2 Small tax and bookkeeping firm tools (no stored tax data)

Sources: research/niches/tax-firm-tools/pain-points.md and competitors.md (checked 2026-11-05). Evidence base: 294
hand-coded r/taxpros and r/Bookkeeping threads (2025-01 to 2026-11), the three TaxDome repricing threads (378 comments,
105 authors), primary pricing pages, app store ratings.

Trigger: TaxDome moved from per-seat ($800 to $1,200 a seat a year until at least 2026-10-07) to per-active-client
($1,500 floor for 150 clients, 400 clients $4,125, 1,000 clients $9,000, AI/MCP/API behind $200/mo)
(https://taxdome.com/pricing, https://web.archive.org/web/20261007233519/https://taxdome.com/pricing). Nine firms
posted bills: 8 rise 1.9x to 5x, 1 falls. Existing customers move at their first renewal on or after 2027-01-01, so
switching runs through 2027. G5 passes easily (37,615 tax prep plus 63,177 CPA employer offices, BLS 2024).

Top pains (thread counts, Round 3 coding):

| Rank | Pain | Threads | Score | Needs tax data |
|---|---|---|---|---|
| 1 | PM vendor repricing and lock-in | 9 repricing + 6 lock-in, plus 378 TaxDome comments | 75 | No for the pain itself |
| 2 | Prospect intake, proposals, engagement letters, deposits | 16 + 23 | 64 | No |
| 3 | Tax prep software price and quality | 22 | 64 | Yes (out) |
| 4 | Forced payment processor change and fees (CPACharge to Stripe, Canopy ACH 1%) | 22 | 48 | No |
| 5 | Client portal and document collection | 28 | 48 | Yes (out) |
| 6 | Billing, collections, pay before delivery | 26 | 45 | No |
| 7 | Chasing clients for documents and signatures | 27 | 40 | Mostly no, weak WTP |
| 8 | Status, deadline and workload tracking | 17 | 36 | Low, keep browser-side |

Against: top-voted replies say take payment up front and stop chasing ("After 3 emails, I don't worry about it",
+125). Clients like the incumbents' portals (TaxDome app 4.91 from 42,774, Canopy 4.86 from 24,360). Cheap tools
exist for every no-tax-data gap (Anchor $0 to the firm, Ignition, TaxFlow $19, Financial Cents $19, Google Sheets).
Firms say November is too late to switch.

Competitors:
- Strengths: TaxDome's client app is the moat. Cheaper suites exist for solos (Financial Cents $228/yr, Drake Portals
  $349.95, Karbon $708, Canopy $888). Karbon is strong on workflow and email.
- Weaknesses: TaxDome's opaque rate card, prospects counted as billable for 12 months, pipelines called too complex
  ("$4500" consultant setup), hard data export from TaxDome and Liscio. AI intake priced for big firms (Soraban 500+
  returns, Truss 300+, U). No solo all-in-one with a top client app under $500 a year.
- Migration costs firms consultant setup, onboarding fees, paying twice, client retraining. Firms decide May to
  November and never switch January to April.

Wedges (all store no tax documents):
1. Prospect front door: branded intake, scoping questions with no SSNs or income, quote, deposit via the firm's own
   Stripe, convert to the PM only after payment. $19/mo or $149/yr. Tied to the live complaint. Risks: TaxDome can
   exempt leads, Calendly plus Jotform plus Stripe is free. Have a lawyer confirm 7216 treatment of pre-engagement data.
2. Flat-fee return-status board for Truss, StanfordTax, SafeSend and Liscio stacks, $15 to $29/mo, local-only mode.
   Crowded and cheap competitors. Without API status sync it is a spreadsheet.
3. Browser-only TaxDome renewal and switch calculator. Free, $29 renewal PDF, disclosed referrals. Funnel for 1 and 2.

### 2.3 W-2 code TT (qualified overtime) and TP (tips)

Sources: research/niches/w2-tips-overtime/pain-points.md and competitors.md (checked 2026-11-05). Evidence base: 187
distinct users across 41 r/Payroll and r/QuickBooks threads (June 2025 to November 2026), Intuit and Sage community
threads, vendor help pages, IRS FS-2026-13.

Rule that makes the gap: TT holds only the FLSA half-time premium for hours over 40 in a workweek, at a regular rate
that includes shift differentials and nondiscretionary bonuses. State daily overtime, double time, union and policy
overtime do not count, so payroll registers are wrong for TT by design. W-2s due 2027-02-01. Employees can deduct only
what box 12 TT shows, so W-2c requests follow. The deductions end after tax year 2028: three W-2 seasons.

Top pains (distinct users, keyword coding with spot checks):

| Rank | Pain | Users / threads |
|---|---|---|
| 1 | Separating FLSA overtime from state daily, union, policy, double-time overtime | 57 / 22 |
| 2 | Payroll vendor TT output wrong or missing | 32 / 17 |
| 3 | Regular rate inputs left out (differentials, bonuses, multiple rates) | 30 / 16 |
| 4 | Employees asking, expecting the deduction, disputing amounts | 29 / 13 |
| 5 | Manual rebuild in Excel from punches | 28 / 17 |
| 6 | Workweek vs pay period mismatch, only summary hours available | 28 / 16 |
| 7 | Backfilling January to setup date, W-2c after errors | 13 / 10 |
| 8 | Tips: auto gratuities, cash vs card split, TTOC codes, a QuickBooks 941 bug | about 12 / 6 |

Buyer counts: 2,152,380 private establishments in CA, CO, NV and AK (18% of US), 108,704 restaurants there, 100,792
tax-prep and CPA offices (BLS QCEW). No count of bookkeepers who run client payroll.

Competitors:
- Strengths: most cloud payroll suites now fill TT for the easy case (hours over 40 at 1.5x). Toast publishes its
  formula, Patriot refuses tips without a TTOC. Tie-Out Press (offline Excel kit, $49 / $199 / $399 per firm, free
  browser spot check) already sells the accountant check with a correct per-workweek method.
- Weaknesses: QuickBooks Desktop is the most complained-about (Intuit threads of 153 and 46 replies, January to June
  2026). Accounting CS and Drake presets miss bonuses and differentials. Many vendors publish no method. Tie-Out Press
  has no vendor importers, no tips, no daily overtime. Filing tools compute nothing.

Wedges (all browser-only, store nothing, launch under $100):
1. TT tie-out for bookkeepers: read vendor payroll exports, rebuild workweeks, compute regular rate and premium, flag
   daily-OT and bonus weeks, diff against the payroll's TT, print a W-2c worksheet. $79 per season to 25 EINs, $149
   unlimited. Best wedge. 40 to 80 build hours, so only the low end lands before January W-2 prep.
2. QuickBooks Desktop qualified-overtime backfill, $39 per company per year. Build as a mode of wedge 1, since an
   Intuit fix would kill it.
3. Tips and TTOC mapper for restaurants, mapper free, $29 per location per season. Weakest: payroll dropdowns cover
   TTOC, TipHaus already sells tip exports, only about 4 tip complaints found.

Against: most posters are mid-size employers with an HRIS. Small single-rate employers say QuickBooks handled it.
Penalties are modest ($60 to $340 per W-2, twice). Correctness is the whole product, and fixtures must come from real
anonymized exports, which nobody has yet. The red team found IRC 7216 covers income tax returns, not W-2s, and a
browser-only tool receives no data, so the Safeguards Rule does not reach it.
