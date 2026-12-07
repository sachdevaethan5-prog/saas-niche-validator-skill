# Finding candidate niches

Use this to generate candidate niches before validation: which discovery methods to run first, which catalysts are
alive, how to judge a vertical, and which verticals are already saturated.

Recheck after: facts in this file go stale. Recheck anything older than 6 months before relying on it in a verdict.
Catalyst dates go stale fastest: recheck any deadline monthly, and weekly inside its last 90 days.

Marks: (U) = seen only at a secondary source or search snippet. (vendor) = a company selling the fix.
Self-reported = the company's or founder's own claim. "My arithmetic" in the research is kept as "arithmetic".

## Ranked discovery methods

Rank is a judgment from the evidence: strength of verified winners, then false-positive rate, then effort.
False positive = the method points at a niche with no paying buyers or a dead catalyst.
Source: research/discovery-methods.md (checked 2026-11-04), updated by research/catalysts-rerun.md (2026-11-05).

| Rank | Method | Best verified evidence | Effort | False-positive rate | How to run it |
|---|---|---|---|---|---|
| 1 | Founder-market fit (own job, industry, family trade) | NBER 2x top-growth rate for 3+ years in-industry. Shopify, ServiceTitan, ProjectionLab | Low inside the domain, impossible outside | Low to medium. The buyer is known, the niche can be too small | Log every repeated manual task, workaround and complaint. Count repeats per month. Keep a list of problems, not ideas |
| 2 | Platform deadline catalysts | Atlassian Marketplace's latest $1B took 9 months. DC end of life fixed at 2029-03-28. Shopify checkout upgrades | Low, dates are published | Low for the date. Medium for the product (the platform may ship its own migration tool, as Salesforce did) | Read deprecation pages and changelogs. List every app or workflow that breaks on the date |
| 3 | Regulation catalysts, filtered | Avalara (Wayfair), Motive (ELD), both from public filings | Medium | High for federal agency rules in 2025 to 2026. Lower for statutes, finished rules, state laws in force | Act only on a statute or finished rule with a fixed date, a fine or lost sale, and a product that stays useful if the rule dies |
| 4 | Marketplace gaps | Shopify paid developers $1.3B in 2025. Veeva $3.2B on Salesforce. Zapier from forum requests (U) | Medium | Medium, plus platform risk | Sort a category by installs, read 1 to 3 star reviews of the top apps, read the platform's feature-request forum |
| 5 | Unbundling spreadsheets and templates | ProjectionLab $1M ARR (self-reported). Template shops (U) | Low. Selling a template is a cheap test | Medium to high. Individuals buy templates, businesses may not pay monthly | Find a template with many sales and reviews asking for what a spreadsheet cannot do (sync, multi-user, reminders) |
| 6 | Following the money | None verified | Medium | Unknown. In theory low, money is already spent | Job posts and freelance listings for the same manual task across many firms. Government spend on a repeated purchase |
| 7 | Trend sources (Google Trends, Exploding Topics) | Only the trend tools themselves | Low | Highest | Timing check only, on a niche found by methods 1 to 6 |

Why trend tools rank last: Google Trends is a normalized 0 to 100 sample, never absolute volume, and low-volume terms
show as 0 (support.google.com/trends/answer/4365533, checked 2026-11-04). A rising trend says nothing about pain or
budget. Base rate to beat: "no market need" is the top failure reason in CB Insights post-mortems, 35% to 42% across
updates (U, founder self-reports). Methods that start from a buyer already spending money attack it most directly.

## Founder-market fit evidence

| Fact | Source (checked 2026-11-04) |
|---|---|
| 2.7 million US founders of firms with 1+ employee. 3+ years in the same 2-digit industry doubles the rate of reaching the top 1-in-1,000 growth tier. Mean founder age at the fastest-growing firms 45.0 | nber.org/digest/jul18/w24489.shtml, AER: Insights 2(1) 2020, aeaweb.org/doi/10.1257/aeri.20180582 |
| Limit: not SaaS-specific. Short or part-time experience counts for less | same |
| Shopify began as store software for the founder's own snowboard shop | npr.org/2019/08/02/747660923/shopify-tobias-l-tke |
| ServiceTitan began as software for the founders' fathers' contracting and plumbing businesses | servicetitan.com/about-us (self-description) |
| ProjectionLab: founder's own FIRE planning tool. $150 MRR in May 2021 to $1M ARR in June 2025, bootstrapped, solo for two years | projectionlab.com/blog/we-reached-1m-arr-with-zero-funding (self-reported) |
| Paul Graham: the best ideas are "organic", from the founders' own experience. Brainstormed ideas sound plausible but tend to be bad. "Schlep" and "unsexy" filters keep boring ideas open | paulgraham.com/startupideas.html (2012) |

Vertical SaaS origins (research/vertical-saas.md, 16 companies, checked 2026-11-04): 5 founders were from the trade or
had the pain themselves (ServiceTitan, Procore, Tekmetric, Ascend, Boulevard), 4 were outsiders who embedded with
operators (Toast door to door, Boulevard at the front desk for up to a week (U), Clio via a law society job (U),
Bikedesk). 3 started consumer-facing or payments-first and moved to the merchant's system of record (Toast, Housecall
Pro, Owner.com). 6 to 14 years from founding to scale is normal (Toast 8 years to $665M revenue, Mindbody 14 years to
IPO, Procore about 12 years to its first institutional round). Slow first years are normal: Jobber had 3 customers at
$29 after a year (U).

## Mining your own job or industry

1. Keep a running log during shifts or work weeks: task, who does it, how long, what tool or workaround, how often.
   Count repeats per month. A task seen once is not a niche.
2. Note where money changes hands (deposits, invoices, memberships, rentals). Those workflows support payments
   revenue later.
3. Note what the incumbent system does badly. Trade panels name the gaps: in a 9-owner bike retail panel, price rises
   came up 4 times, dated interface 2, two-way texting 2, workshop flags on purchase orders 2, online booking 1
   (bicycleretailer.com/industry-news/2026/10/13/state-retail, checked 2026-11-04). All open requests were
   service-department features.
4. Wedge on the workflow, not the system of record. A workshop or service tool that integrates with the POS avoids
   hardware and the 10-year switching cycle (Bikedesk and Bikebook both led with the workshop).
5. Look for segments priced out of the incumbent: Bikebook built for independent mechanics who could not afford the
   software bigger shops use (bikebiz.com, 2025-02-18).
6. Count the buyers before building. Domain access does not make a market: the bike service layer scored 14/26 and is
   crowded (see vertical scores).
7. Ask the founder profile whether a pilot at the founder's own workplace is allowed. Do not assume it.
8. Owner conversations are the strongest source for local retail verticals. No public board was found where US shop
   owners discuss shop software at volume (research/user-voice-access.md, 2026-11-05).

## Catalysts: what held and what did not

**Lesson: federal agency rules are unreliable catalysts.**
- Wave 1 (2026-11-04): of 9 US federal catalysts, 7 were killed, vacated, suspended, delayed or reversed before or at
  their deadline. Anyone who built a BOI filing tool in 2024 lost the market in March 2025 (the release was
  2025-03-21, Federal Register publication 2025-03-26. Audit C16 says probably both dates refer to the same rule).
- Rerun (2026-11-05): all 5 pending federal agency rulemakings rechecked were dead, delayed or reversed: HIPAA Security
  Rule (moved to "Long-Term Actions", final listed 07/2027), OSHA heat (supplemental proposal 12/2026, final 10/2027),
  EPA PFAS 8(a)(7) (start moved to 2027-01-31 at the latest, still moving), DOL independent contractor (still a
  proposal), DOL 2024 overtime rule (vacated, removed 2026-05-15).
- Agencies push their own dates: ADA Title II by one year, FSMA 204 by 30 months, CMMC Phase 2 suspended 2026-07-13 (U).

**What held:** statutes, finished rules with fixed dates, state laws already in force, and platform deadlines.
Platform deadlines are the most reliable because the platform wants the migration and gains from it, and the
affected customers already buy add-ons.

**Rule:** act only on a catalyst that (1) comes from a statute or a finished rule, (2) carries a fine or a lost sale,
and (3) leaves a useful product if the rule dies. Prefer a rule that has survived its first court challenge.
Fear-only products draw regulators: the FTC ordered accessiBe to pay $1M for claiming its AI overlay made sites WCAG
compliant (2025, U, techcrunch.com/2025/01/03/ftc-orders-ai-accessibility-startup-accessibe-to-pay-1m-for-misleading-advertising).

**Dead or moved, do not build on** (checked 2026-11-04 and 2026-11-05):

| Catalyst | What happened | Source |
|---|---|---|
| CTA BOI reporting, US companies | Removed by interim rule 2025, made permanent by final rule 2026-08-11 | fincen.gov/boi |
| FTC click-to-cancel | Vacated by the Eighth Circuit 2025-07-08 (U) | agg.com |
| FinCEN residential real estate rule | Vacated 2026-03-19 (U) | gibsondunn.com |
| CMMC Phase 2 | Suspended 2026-07-13 (U) | wilmerhale.com |
| California SB 261 climate reports | Enjoined 2025-11-18 (U) | foley.com |
| 1099-K $600 threshold | Reverted to $20,000 and 200 transactions | irs.gov IR-2025-107 |
| DOL 2024 overtime rule | Vacated, text removed 2026-05-15 | federalregister.gov/d/2026-09839 |
| HIPAA Security Rule overhaul, OSHA heat, DOL contractor | Still proposals | reginfo.gov RIN 0945-AA22, 1218-AD39, federalregister.gov/d/2026-03962 |
| Colorado AI Act SB 24-205 | Repealed, replaced by narrower SB 26-189 effective 2027-01-01 (U) | ropesgray.com |
| Alive but no buying trigger | $2,000 1099-NEC/MISC threshold (fewer forms, PL 119-21 sec. 70433), sales tax nexus (states dropping the 200-transaction test, IL from 2026-01-01) | govinfo.gov PLAW-119publ21, tax.illinois.gov |

## Live catalyst calendar (from 2026-11-05)

Status: P = checked at a primary source, U = secondary only, M = still moving. Sources: research/discovery-methods.md
(2026-11-04) and research/catalysts-rerun.md (2026-11-05). Where the two disagree, the rerun wins.

| Date | Catalyst | Who must act | Status |
|---|---|---|---|
| In force | 42 CFR Part 2 SUD records, compliance 2026-02-16, OCR enforcement started | SUD programs and providers. EHR vendors serve them. High liability | P (snippets of hhs.gov) |
| In force | FTC fees rule 16 CFR 464 (live events, short-term lodging) since 2025-05-12. StubHub agreed to pay $10M (2026-04-09) | Ticket sellers, rentals, hotels | P (ftc.gov snippet) |
| In force | State junk-fee laws: CO 2026-01-01 (P), CT 2026-07-01, MA 2025-09-02 up to $5,000 per violation, VA, CA SB 478 (U) | Most sellers in those states | P/U |
| In force | State pay transparency: IL, MN 2025-01-01, NJ 2025-06-01, VT 2025-07-01, MA 2025-10-29 | Employers over each state's size (IL 15+, MN 30+, NJ 10+, VT 5+, MA 25+) | P (snippets) |
| In force | CCPA regulations 2026-01-01. Indiana, Kentucky, Rhode Island privacy laws 2026-01-01 | Covered businesses | P / U |
| In force | COPPA amended rule, full compliance 2026-04-22 | Child-directed sites and apps | U |
| In force | CPSC eFiling of certificates 2026-07-08 (FTZ entries 2027-01-08) | Importers of regulated finished goods, including bikes and e-bikes. Brokers already file | P |
| In force | California SB 1271 e-bike battery certification 2026-01-01 | CA sellers of new e-bikes and batteries | U on which standard |
| In force | NJ e-bike registration (P.L.2025, c.285), signed 2026-01-19, MVC registrations from 2026-06-26 | Riders. Sellers only "make the applicable registration forms available" | P |
| In force | EU e-invoicing: Belgium Peppol B2B 2026-01-01. Poland KSeF 2026-02-01 (large) and 2026-04-01 (rest). France receiving for all and issuing for large and mid-size 2026-09-01 | EU VAT businesses | P (fr), snippets (be, pl) |
| 2026-12-01 | NJ RetireReady, 20 to 24 employees | NJ employers with no plan. Free state program | P |
| 2026-12-02 | EU AI Act watermarking for systems placed before 2026-08-02 | AI content providers in the EU | U |
| 2026-12-31 | Germany: end of paper or PDF invoices for most firms (2027-12-31 if turnover up to EUR 800,000) | German businesses | snippets |
| 2027-01-01 | Poland KSeF fines start. Germany issuing. CCPA ADMT compliance. Colorado SB 26-189. Maryland FAMLI deductions (0.9%, split, under-15 employers pay only the employee share) | as named | P / U |
| about 2027-01-19 | NJ e-bike fee waiver and the one-year online e-moto sale ban end (computed from enactment) | NJ riders and sellers | P (statute) |
| 2027-01-31 at latest | EPA PFAS 8(a)(7) submission window opens, or 60 days after a pending rule. 6 months, 12 for small article importers | Manufacturers and importers | P, M |
| 2027-02-01 | First W-2s with box 12 TP (tips) and TT (qualified overtime premium only), box 14b occupation code. Overtime also on 1099-NEC box 1d. No penalty relief after TY2025 | Every employer with tipped or FLSA-overtime workers, and their bookkeepers | P (irs.gov/instructions/iw2w3, Notice 2025-62) |
| Early 2027 | Form 1098-VLI for 2026 car-loan interest of $600+ per loan. Dealers who finance their own sales are named | Small dealers, small auto lenders | P (irs.gov/instructions/i1098vli). Due date not read |
| 2027-02-17 | NJ RetireReady, 10 to 19 employees | NJ employers | P |
| 2027-04-26 | ADA Title II web and app accessibility, entities of 50,000+ population (moved from 2026-04-24) | Cities, counties, state agencies, public colleges | P (govinfo.gov FR-2026-04-20) |
| 2027-04-30 | Maryland FAMLI first payment | MD employers | P |
| 2027-06-07 | First EU pay-gap reports, 250+ staff | EU employers | U |
| 2027-07-01 | De minimis repeal for commercial shipments (PL 119-21 sec. 70531). Already suspended since 2025-08-29 (U), so most sellers adjusted | E-commerce importers | P |
| 2027-09-01 | France: SMEs and micro firms issue e-invoices | French businesses | P |
| 2027-09-26 | Delaware pay transparency, more than 25 employees | DE employers | P (snippet) |
| 2027-12-02 | EU AI Act Annex III high-risk (hiring, credit, education) | EU providers and deployers | U |
| 2027-12-31 | CCPA risk assessments due for processing started before 2026 | CCPA-covered businesses | P |
| 2028-01-01 | Germany small firms issue e-invoices | | snippets |
| 2028-03-30 | Last day for existing Atlassian DC customers to buy licenses, expansions, DC apps | Jira, JSM, Confluence, Crowd DC customers | P (atlassian.com/licensing/data-center-end-of-life) |
| 2028-04-01 | CCPA attestation. First cybersecurity audit certifications (revenue over $100M) | | P |
| 2028-04-26 | ADA Title II for entities under 50,000 and special districts | Towns, school and utility districts | P |
| 2028-07-20 | FDA FSMA 204 food traceability (moved from 2026-01-20) | Listed-food supply chain | U |
| 2028-08-02 | EU AI Act Annex I | Product makers | U |
| After TY2028 | Tip, overtime and car-loan interest deductions end (PL 119-21 secs. 70201 to 70203). The W-2 and 1098-VLI markets last three filing seasons unless extended | | P |
| 2029-03-28 | Atlassian Data Center end of life. Products and Marketplace apps go read-only (Bitbucket, Bamboo, Jira Align DC excluded) | All DC customers and DC app vendors | P |
| 2029-04-01, 2030-04-01 | CCPA cybersecurity audits, $50M to $100M, then under $50M revenue | | P |
| 2029-12-31 | Veeva CRM on Salesforce support ends. Salesforce now sells a competing CRM to Veeva customers | | P (Veeva FY2026 10-K) |

Watch, not live: HIPAA Security Rule (07/2027 on the agenda, long-term), OSHA heat (10/2027), FTC rental housing fees
(advance notice only), CPSC lithium-ion micromobility battery standard (proposed 2026-06-24, 91 FR 38162, no effective
date).

Information-return penalties for forms due after 2026-12-31 (irs.gov/instructions/iw2w3, sections 6721 and 6722,
charged separately for filing and furnishing): $60 per form if fixed within 30 days, $130 by August 1, $340 after.
Lower caps for gross receipts up to $5M. At least $690 per form for intentional disregard, no cap.

**Ranked live catalysts** (catalysts-rerun.md, 2026-11-05. Fit was judged for a solo builder with finance or payroll
skills. Re-rank against the founder profile):

| Rank | Catalyst | Software today | Case against |
|---|---|---|---|
| 1 | W-2 TP/TT reporting | Payroll suites must add the codes (OnPay $49 + $6/worker, onpay.com/pricing). E-file $2.75/form (taxbandits.com/pricing). ezPaycheck claims support (U, vendor) | Most employers get it free in their payroll. Gap is employers on basic or desktop payroll and their bookkeepers. TT is the FLSA premium only (state daily overtime and contract overtime excluded, regular rate includes bonuses). Not counted. Seasonal, 3 seasons |
| 2 | Form 1098-VLI | TaxBandits, Tax1099, Sovos (prices not read) | Qualification test (personal use, first lien, post-2024 loan, US final assembly (U)) is where mistakes cost most. No buyer count. Same 3-year window |
| 3 | FTC fees rule plus state all-in pricing | Law firms, no tool seen | Buyers want a lawyer's opinion. Legal-advice risk |
| 4 | NJ e-bike registration | None. MVC form BA-49EB is free | Seller duty is one form handoff. A printed handout beats a subscription. Best as a feature in a shop tool or a free rider helper |
| 5 to 11 | CPSC eFiling, de minimis, NJ RetireReady, Maryland FAMLI, EU e-invoicing, pay transparency, Part 2 | Brokers, free state portals, payroll suites, accredited platforms, HR software, EHR vendors | Each already served or liability-heavy |

Correction carried from the rerun: NJ riders 17+ can use any driver license. Riders 15 to 17, or anyone without a
license, need a moped (class F) license (MVC advisory 2026-06-23). The wave 1 claim "15+ need an e-bike or driver's
license" is wrong.

## Platform and marketplace facts

| Fact | Source (checked 2026-11-04) |
|---|---|
| Shopify paid developers $1.3B+ in 2025, 21,000+ apps. Average about $62K per app per year (arithmetic, distribution unpublished and surely skewed) | shopify.com/news/billion-dollar-ecosystem |
| Shopify revenue share: 0% on the first $1M lifetime gross from 2025-01-01, then 15%. Over $20M App Store revenue or $100M company revenue pays 15% on all. $19 registration. The $1M used to reset yearly | shopify.dev/docs/apps/launch/distribution/revenue-share |
| Atlassian Marketplace passed $7B lifetime. Latest $1B in 9 months. 6,000+ Cloud apps | atlassian.com/blog/teamwork/atlassian-marketplace-7-billion (2026-10-26) |
| Platform risk: Shopify changed its share in 2025. Salesforce competes with Veeva. Reddit's 2023 pricing would have cost Apollo about $20M a year on about $500K revenue (U) | Veeva 10-K, techcrunch.com |

## Vertical SaaS checklist (score each 0 to 2, max 26)

Source: research/vertical-saas.md (checked 2026-11-04).

1. **Control point.** Can it become the system of record or the core daily workflow? [Tidemark VSKP, tidemarkcap.com/vskp]
2. **Money flows through it.** Does the customer's revenue pass through the workflow (POS, bookings, invoices, deposits)?
3. **At-bats.** How many buyers shop for software each year? A 10-year keep means about a tenth in market yearly. Wins = at-bats x coverage x win rate. [Tidemark Know Your TAM]
4. **Quadrant.** Location count x revenue per account. Few locations and low ARPA is bootstrap-only (fine for a solo founder). [Tidemark market structure]
5. **Layer cake.** At least two follow-on products the buyer already pays for elsewhere (payments, payroll at $10 to $25 per employee per month, lending, insurance, texting). [bvp.com/atlas/ten-lessons-from-a-decade-of-vertical-software-investing]
6. **Extension.** Reach the shop's customers, suppliers or employees.
7. **Formation and access.** Helping new shops open or reach supply earns about 10x the usual take rate. [Tidemark]
8. **Retention by price.** ARPA above about $50 a month. ChartMogul (vendor, 2,100+ companies): under $10 a month, top-quartile logo retention 63% a year. Over $500, 86% logo and 109% net. Under $50, top-quartile gross revenue retention 60% to 70%.
9. **Channel concentration.** A trade show, body, distributor or supplier that reaches most buyers.
10. **Incumbent fatigue.** Real users call the incumbent dated or expensive.
11. **Founder access.** Trade experience or a path to sit at the front desk. Score this from the founder profile.
12. **AI labor angle.** Admin or service labor the product can take over and price against. a16z: capturing 10% of one $60k admin salary doubles a $6k ACV (a16z.com/vertical-saas-now-with-ai-inside, 2024-09-20).
13. **Expansion over size.** A path to raise revenue per account and add adjacent verticals. Euclid: across about 100 public companies only six had ARR above 15% of stated TAM, and TAM barely tracked value once ARR existed (insights.euclid.vc/p/market-sizing-in-vertical-software-425).

## Embedded payments economics

| Company | Payments or usage share of revenue | Net take | Source (checked 2026-11-04) |
|---|---|---|---|
| Toast FY2025 | Fintech 81.9% ($5,037M of $6,153M) | Fintech gross profit 0.59% of $195.1B GPV. Fintech gross margin about 23%. Still about 63% of subscription plus fintech gross profit. Per location about $7,000 fintech GP and $5,700 subscription a year | Toast 10-K FY2025, sec.gov/Archives/edgar/data/1650164/000165016426000057/tost-20251231.htm |
| Mindbody 2014 | Payments 37% | about 0.69% of volume (Q1 2015) | Mindbody S-1 2015 |
| ServiceTitan FY2026 | Usage 22.2% ($213.1M of $961.0M) | 0.26% of $82.1B invoiced (not processed). About $89,000 revenue per customer, mid-market | sec.gov ttan-ex99_1.htm (2026-03-12) |

Rule: payments share rises with how much of the customer's money moves inside the product (restaurants 82%, studios
37%, contractors 22%). Pick a workflow where money moves inside the software.

Payfac-as-a-service buy rates (vendor pages, checked 2026-11-04):

| Provider | Platform cost |
|---|---|
| Stripe Connect, you set pricing | $2 per monthly active account, 0.25% + $0.25 per payout, on top of processing from 2.9% + $0.30. On list prices the platform earns nothing unless it charges above list |
| Finix | Interchange + 0.30% + $0.15, $2.50 per active sub-merchant a month, $30 per dispute, $10,000 per extra data migration |
| Rainforest | Interchange + 0.30% + $0.30 (under $5M a month), $15 per dispute, terminal $11.25 a month |
| Tilled | 70% revenue share + $500 a month (under $5M), 80% + $2,500 above |

Worked example (arithmetic, assumes 2.0% blended interchange, not verified): one shop with $600,000 a year on cards,
$75 ticket, priced at 2.9% + $0.30, nets about $3,465 a year on Rainforest and about $4,770 on Finix. That is 58 to 80
bps, in line with Toast's 59 bps and Tidemark's 50 to 100 bps band, and about equal to a typical subscription. Tilled
needs two or more such shops to cover its fee. Rainforest (vendor) says nearly half of platforms report net take
above 90 bps, and most sit 15% to 30% below adoption targets (rainforestpay.com/benchmarks).

What payments cost the founder: underwriting and risk fees, disputes at $15 to $30 each, PCI ($35 a month at Finix
while non-compliant), 1099-K issuance, terminal logistics. Add payments only once customers rely on the core product.
Start simple: deposits or card-on-file for service tickets. Payments only help where no incumbent has locked
processing: Lightspeed pushes its own processor on bike shops (reddit.com/r/BikeShop/comments/1g9o7ww/, 2024-10-22).

## Vertical scores: saturated and open

Scores use the checklist above, judged on research/vertical-penetration.md evidence (checked 2026-11-05). Counts are
BLS QCEW 2024 private establishments (data.bls.gov/cew/data/api/2024/a/industry/CODE.csv), which omit nonemployers, so
tax preparers, detailers and repair trades are floors. Item 11 (founder access) was scored for one founder profile.
Rescore it at run time.

| Vertical | Score | Buyers (best count) | Incumbent and price | Adoption found | Verdict |
|---|---|---|---|---|---|
| Small tax and bookkeeping firms | 20 | 37,615 tax prep + 71,408 bookkeeping establishments. 879,698 PTINs (U, IRS stats as of 2026-08-01) | TaxDome $800 to $1,200 per user a year (U), repriced about 2026-11-02. Financial Cents from $19 a month | 37% practice management (2020, U) | Open. Finalist |
| Gyms and climbing walls | 16 | 44,983 fitness establishments. 875+ North American climbing gyms (U) | Rock Gym Pro $115 to $550 a month. PushPress free to $229 plus 2.75% to 4.99% | none | Hold. Gym booking crowded, no climbing complaints found |
| Music stores and repair | 15 | 3,690 music retailers | AIM modules $445 to $745 (U), Rain, Music Shop 360, Reservety | none | Open, low confidence. Recurring school rental billing, NAMM as channel. No user voice collected. Climbing gyms replace it if a voice pass finds nothing |
| Financial advisors | 15 | 16,544 SEC advisers (investmentadviser.org) | Wealthbox $59 to $99 per user a month | CRM nearly 90% (Kitces, U) | Saturated. Drop. No money flow, compliance-heavy |
| Bike shops, service layer | 14 | 8,659 US shops (bicycleretailer.com, 2026-03-09), about 18% e-bike-only | Lightspeed X-Series $89 to $289. Hubtiger $52 to $125 (claims 2,000+ shops, about 23%). Ikeono $49 to $159 | none | Open but crowded. POS layer taken, 6+ Shopify POS repair apps |
| Insurance agencies | 14 | about 37,000 independent agencies (insurancejournal.com, 2026-09-24) | HawkSoft $94 per user a month plus base (U) | AMS 82% (2016, U) | Saturated. Drop. Carriers bill premiums |
| Rental outfitters | 13 | 3,342 | Booqable $29 to $149, Hubtiger Rental $42 to $315 | none | Fold into a bike and outdoor cluster |
| E-bike-only dealers | 13 | about 1,560 (arithmetic) | generic POS | none | Fold into bike cluster |
| Phone repair | 12 | 16,134 (includes precision repair) | RepairDesk $99 to $149 + 2.4% to 2.6% | none | Drop. Incumbents own POS and payments, no channel |
| Student and Greek finance | 12 | 5,500 to 6,100 chapters (U) | Greekbill $18 per member per semester + 3.5% | none | Drop. HQs pick one vendor, officers turn over yearly, campus clubs' money sits with the school |
| Churches and nonprofits | 11 | 356,642 congregations (U) | Planning Center free core, giving 2.15% + $0.30. Givebutter free | 89% ChMS, 91% online giving (Pushpay 2023, vendor, U) | Saturated with free tools. Drop |
| Small engine repair | 10 | 2,004 repair + 3,774 dealers | ReedPort, RepairShopr, Windward | none | Park as expansion of a service-ticket tool |
| Auto detailing | 10 | 19,736 car washes, detailers mostly nonemployer | Urable $70 to $183 | none | Drop. 12 r/AutoDetailing "software" posts were builders pitching, all scored 0 or 1 |
| Appliance repair | 9 | 6,286 | horizontal field service tools | none | Drop |
| Marinas | 9 | 4,020 | Dockwa "nearly 4,000 marinas" (boattest.com, 2026-06-12), may include free listings | about 99% (arithmetic) | Saturated. Drop |
| Ski and board shops | 8 | unknown | Ascend, Rain, EasyRent | none | Fold into bike cluster as a winter season |

Count corrections (audit-wave1.md): the US bike shop pool is about 8,700. QBP "more than 5,000" and NBDA "over 1,000"
were partial (item 9). Ascend's 2,134 locations are global, not US (C6). Lightspeed's $89 to $289 prices are for
X-Series, not R-Series (C5). Which series US bike shops run is open.

Switching event worth watching: TaxDome repricing. r/taxpros thread with 272 comments, owners quoting $2,100 to $4,800 a
year (reddit.com/r/taxpros/comments/1xlynzl/, 2026-11-02), and "Leaving TaxDome" (1xmmn6d, 40 points, 85 comments).
User posts only. TaxDome's own schedule sits behind a login. Switchers already name Karbon, Financial Cents, Canopy and
Qount. Holding client tax documents triggers Safeguards Rule duties, and firms buy before January.

Gate G5 check (reachable buyers at least 10x customers needed for $10k MRR, arithmetic): tax at $100 a month needs
1,000 reachable, passes. Bike cluster at $100 passes, at $29 needs 3,450 and is marginal. Music at $150 needs 670 of
3,690, passes. Climbing at $200 needs 500 of about 875, passes narrowly.

## Not verified

Motive's S-1 link to the ELD mandate, Avalara's 2019 revenue, Zapier's forum origin at a first-hand source. Any
business produced by job-post or contract mining. App revenue distribution on Shopify or Atlassian. 1098-VLI due
dates. Penalty amounts for EU e-invoicing, NJ RetireReady, Part 2, CPSC eFiling. Counts of employers on basic payroll,
self-financing dealers, NJ e-bike sellers. Census nonemployer counts (API key needed). All adoption rates (vendor
surveys of their own users). Payfac registration cost. The 2.0% interchange assumption.
