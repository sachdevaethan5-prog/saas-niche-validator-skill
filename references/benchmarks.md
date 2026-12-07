# Benchmarks for judging a niche

Use this to put real numbers into a verdict: base rates, churn by price, conversion, fees, CAC, exit value and
seasonal tax-product economics. Each table says which number to use by default. The default is the harsher one.

Recheck after: facts in this file go stale. Recheck anything older than 6 months before relying on it in a verdict.

Labels: (U) seen only at a secondary source. Vendor = the publisher sells a fix for what it measures. Self-reported =
founder or company figure, not verified. Derived = arithmetic on cited inputs, not a published number.

## Rules for using these numbers

- Survey data (SaaS Capital, KeyBanc, Benchmarkit, MicroConf) describes survivors over about $1M ARR or companies that
  chose to answer. Billing data (ChartMogul) includes small self-serve accounts. For a niche starting at zero, use the
  billing data.
- Every revenue directory (TrustMRR, Indie Hackers, MicroConf respondents) is self-selected. The real share reaching
  $10k MRR is lower than any table below shows.
- Conversion benchmarks use different denominators. Store which one each figure uses. Never merge them.
- Report odds bands, never a forecast. Even after an MVP, Rob Walling puts confidence at 50 to 70%
  (https://www.startupsfortherestofus.com/episodes/episode-706-2-20-200-validation-prior-art-and-designing-by-committee-a-rob-solo-adventure,
  checked 2026-11-04).

## 1. Base rates

| Dataset | What it shows | Bias | Source |
|---|---|---|---|
| ChartMogul via Kyle Poyar, 6,525 companies, clock starts at first revenue | 3.3% reach $1M ARR within 1 year, 13.4% within 3, 25.1% within 5, about half within 10. About 1 in 10 reach $10M ARR | Only companies paying for ChartMogul, so already earning | https://www.growthunhinged.com/p/the-odds-of-making-it (checked 2026-11-04) |
| ChartMogul Growth Report 2023, 2,200+ companies | Median 2 years 9 months from first payer to $1M ARR. Best in class 9 months. Median growth 2 to 2.5% a month | ChartMogul says it "naturally" has survivorship bias. Use as an upper bound on speed | https://chartmogul.com/reports/saas-growth-report/2023/ (checked 2026-11-04) |
| TrustMRR revenue distribution, snapshot 2026-11-05 | $0 to $1k 67.7%, $1k to $10k 17.0%, $10k to $100k 10.3%, $100k to $1M 4.0%, $1M+ 1.0%. Page does not say MRR or all-time | Founders opt in, many listing to sell. Skews up | https://trustmrr.com/stats (checked 2026-11-05) |
| BigIdeasDB on TrustMRR, 3,787 startups (U, vendor) | Median MRR $145, 75th percentile $894, 6.1% over $10k | Conflicts with TrustMRR's own 15.3% over $10k. Page returned 429 | https://bigideasdb.com/state-of-indie-saas-revenue-2026 (checked 2026-11-04) |
| Indie Hackers, 937 Stripe-verified products, 2022 | Over 54% make no revenue. About 5% make more than about $8,333 a month | Self-selected | https://dev.to/mateusz_buda_4d53f15c8429/only-5-indie-hackers-products-make-100kyear-22oo (checked 2026-11-04) |
| Indie Hackers solo founders, 970 products (U) | 80.9% under $500 MRR, 6.4% over $5k, 4.8% over $10k | Self-selected. Page returned 403 | https://www.indiehackers.com/post/making-bank-as-a-solo-founder-seems-to-be-rare-3f1ef6ee3e (checked 2026-11-04) |
| MicroConf State of Independent SaaS 2024 | 28% under $1k MRR (founder pages) or 17.7% (search summary of another page). Sample 469 or "just under 700". About 30% grow 1 to 4% a month, about 30% flat or shrinking | Survey of survivors. Report gated. Both figures unsettled (audit C15) | https://microconf.com/founders/0-10k-arr and https://www.startupsfortherestofus.com/episodes/episode-721-7-key-takeaways-from-the-2024-state-of-independent-saas-report (checked 2026-11-04) |
| Stripe Atlas 2025, about 23,000 incorporations | 20% charged a first customer within 30 days. Median 34 days to first payment, counting only those paid within 3 months | Stripe marketing. Not SaaS-only | https://stripe.com/blog/stripe-atlas-startups-in-2025-year-in-review (checked 2026-11-04) |
| Indie portfolios | Pieter Levels about 4 of 70+ projects made money (U). Marc Lou: 3 of 43 earn real money (self-reported) | Survivors who sell to their own audience | https://marclou.com (checked 2026-11-04) |

Default to state in every verdict: about 5 to 15% of products in public, self-selected datasets pass $10k MRR, and the
true share is lower. About two thirds earn under $1k a month.

### Timelines for part-time solo founders

| Milestone | Default | Evidence |
|---|---|---|
| First payment | Weeks to months. Median 34 days for those who charge in 3 months | Stripe Atlas above |
| $1k MRR | 6 to 12+ months | Case studies in build-up research: Plausible about 1.5 years after first payer, Bannerbear 9 to 14 months, ConvertKit about 1 year (U). All self-reported |
| $10k MRR | 18 to 36 months. Use 36 as the base for a part-timer | Bannerbear 13 to 16 months from first revenue, Plausible about 1.6 years, ConvertKit about 2.5 years (U). Most founders were full time by then |
| $10k MRR in 6 months | Only with a large prior audience | Transistor, POST BRIDGE (186.6k X followers). Not a base rate |

No trustworthy dataset gives time to $10k MRR. A "12 to 18 months" figure on dev.to is unsourced (U). Lemkin: bootstrapped
companies take 3 to 4 years longer to traction than funded ones
(https://www.saastr.com/how-hard-is-to-build-saas-from-zero-to-100k-mrr-without-investors/, checked 2026-11-04).

## 2. Churn and retention by price band

| ARPA a month | Default monthly logo churn | Annual retention evidence | Source |
|---|---|---|---|
| Under $10 | 6.1% (6.2% Baremetrics (U)) | Top-quartile logo retention 63.1% a year. Only 2.7% keep NRR over 100%, 5.3% keep GRR over 85% | ChartMogul retention report, 2022 data https://chartmogul.com/reports/saas-retention-report/ (checked 2026-11-04) |
| Under $25 | 6.1% median | | ChartMogul https://chartmogul.com/blog/good-customer-churn-rate/ (checked 2026-11-04) |
| Under $50 | | Top-quartile GRR 60% to 70% | ChartMogul retention report |
| $25 to $100 | 4% (interpolated, not published) | FE's 25-deal sample averaged 4.7% | saas-finance research. Audit item 15: unverified |
| $100 to $500 | 3% (interpolated, not published) | | Same |
| Over $500 | 2.2% median | Top-quartile logo retention 85.7%, NRR 109.3%. 41.1% keep NRR over 100% | ChartMogul both pages |
| ACV $5k+ | 0.8% (GRR 91% a year) | | SaaS Capital 2025 (survivor survey) |

By company size: median monthly logo churn 6.5% under $300k ARR, about 3.7% at $1M to $3M ARR (ChartMogul blog above).
Use the 6.5% end for a new product.

By tenure (Churnkey, vendor, Stripe data, https://churnkey.co/blog/voluntary-churn-benchmarks, checked 2026-11-04):
under 3 months 12.0% a month, 3 to 6 months 7.4%, 9 to 12 months 4.9%, 12+ months 3.2%. Annual churn by price: under $10
40%, $30 to $100 34%, $100 to $1,000 30%. Cohort shape: top quartile keeps 90% at 3 months and 70% at 12, with a second
drop at months 11 to 12 when annual plans renew (ChartMogul retention report).

AI-native products, 2025 data, about 50 companies a band, "directional"
(https://chartmogul.com/reports/saas-retention-the-ai-churn-wave/, checked 2026-11-04):

| Price | Annual GRR | Annual NRR | Monthly revenue churn (derived) |
|---|---|---|---|
| Under $50 | 23% | 32% | 11.5% |
| $50 to $249 | 45% | 61% | 6.4% |
| Over $250 | 70% | 85% | 2.9% |

Rule: an AI product needs a price over about $250 a month or annual prepay.

Rules of thumb (practitioner, mixed definitions): SMB inherent churn about 3% a month (Lemkin). Lenny "good" 2.5 to 5%
for SMB and mid-market, 3 to 5% B2C (https://www.lennysnewsletter.com/p/monthly-churn-benchmarks, checked 2026-11-04).
Above 5% is dangerous (Cohen). 10%+ in low-touch SaaS is "evidence of very poor product-market fit" (patio11,
https://stripe.com/guides/atlas/business-of-saas, checked 2026-11-04).

Trial type and churn (MicroConf 2024, podcast summary only (U)): freemium about 11% a month, card-required trial 5.5%,
no-card trial 6.34%.

## 3. NRR and GRR

| Source | Population | Median NRR | Median GRR | Use |
|---|---|---|---|---|
| ChartMogul AI churn wave, 2025 | B2B at $250k+ ARR, billing data | 82% (upper quartile 97%) | not given | **Default** for a new niche |
| ChartMogul same | B2C | 49% | | Consumer default |
| SaaS Capital 2025, Q1 survey, 1,000+ over $1M ARR | Private B2B | 101% | 91% | Only past $1M ARR and sales-led |
| SaaS Capital, ACV under $12k | Same | 98% (25th pct 90%, 75th 106%) | 90% | Target, not a starting assumption |
| SaaS Capital, bootstrapped | Same | 104% | 92% | |
| SaaS Capital, month-to-month vs annual | Same | 100% vs 101% | 89% vs 90% | Annual barely helps GRR |
| KeyBanc and Sapphire 2025 | Private SaaS | above 100% | 86% in 2023, heading to 90% | |
| Benchmarkit 2025 | B2B | 101% | 88% | |

SaaS Capital PDF: https://www.saas-capital.com/wp-content/uploads/2025/09/RB32WS1-2025-B2B-SaaS-Retention-Benchmarks.pdf
(checked 2026-11-04). It calls 90% GRR "table stakes". Benchmarkit: https://www.benchmarkit.ai/2025benchmarks (checked
2026-11-04).

ChartMogul says annual plans run 10 to 20 points higher NRR than monthly. SaaS Capital shows only 1 point of GRR. Both are
true for different populations. Model annual billing as a cash and fee benefit, not a retention fix.

Default expansion: 0% under $50 a month unless the niche has seats or usage.

## 4. Trial, signup and landing page conversion

| Benchmark | Figure | Denominator | Bias | Source |
|---|---|---|---|---|
| Unbounce SaaS landing page | Median 3.8% (all industries 6.6%). Email traffic 16.9%, paid search 4.1%, paid social 2.9%, display 0.3%. 5th to 7th grade copy 12.9% vs 2.1% | Any page goal (signup, lead, demo) | Vendor. 2024 report. Top quartile 11.6% is (U) | https://unbounce.com/conversion-benchmark-report/saas-conversion-rate/ (checked 2026-11-04) |
| First Page Sage, 89 SaaS (71% B2B), page dated 2026-11-02 | Opt-out (card): 2.7% visitor to signup, 49.3% to paid, 13.3 payers per 1,000 visitors. Opt-in: 7.7%, 17.2%, 13.2 per 1,000 | Any signup that pays once | Agency client data, not auditable. Older "18.2% / 48.8%" edition is superseded (audit C8) | https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/ (checked 2026-11-04) |
| Lenny and Poyar, 1,000+ products, 2023 | Free trial good 8% to 12%, great 15% to 25%. Freemium good 3% to 5%, great 6% to 8%. Visitor signup: trial 5%, freemium 9% | Within 6 months | Self-selected survey | https://www.lennysnewsletter.com/p/what-is-a-good-free-to-paid-conversion (checked 2026-11-04) |
| ChartMogul and ProductLed, 200 products, 2026 | Median free-to-paid 8%. Card required good 25% to 35%, about 30% typical. No card good 4% to 6%. Freemium good 3% to 5% | Trial starts | Vendor, small sample | https://chartmogul.com/reports/saas-conversion-report/ (checked 2026-11-04) |
| Tunguz | Freemium 2 to 4% | | Opinion | https://tomtunguz.com/the-freemium-game-plan/ (checked 2026-11-04) |
| Lenny waitlist | 5 to 25% to paid. About 20% if released within a month, under 10% after 3 months | Waitlist signups | Informal poll | https://www.lennysnewsletter.com/p/what-is-good-waitlist-conversion (checked 2026-11-04) |
| Activation | SaaS average 36%, median 30%. Median activation window 10 days | | Survey | https://www.lennysnewsletter.com/i/77646597/what-is-activation-rate (checked 2026-11-04) |

Default funnel for the model: 13 payers per 1,000 targeted visitors (First Page Sage, both trial types). Skok's 5% and
10% are illustrative only. Replace every default with the niche's own test.

Requiring a card changes who signs up, not how many pay.

## 5. Payment fees at low price points

| Processor | Rate | $10 charge | $29 | $49 one-time | $50 | $500 | Source |
|---|---|---|---|---|---|---|---|
| Stripe card | 2.9% + $0.30. +1.5% international, +1% currency | 5.9% | 3.9% | 3.5% | 3.5% | about 3% | https://stripe.com/pricing (checked 2026-11-04) |
| Stripe + Billing (0.7%) | | 6.6% | 4.6% | | 4.2% | | Same |
| Stripe + Billing + Tax (0.5%) | | | 5.1% | 4.0% (Tax only) | | | Same |
| Paddle (merchant of record) | 5% + $0.50 | 10% | 6.7% | | 6% | 5.1% | https://www.paddle.com/pricing (checked 2026-11-04) |
| Lemon Squeezy (merchant of record) | 5% + $0.50 | | | 6.0% | | | https://www.lemonsqueezy.com/pricing (checked 2026-11-05) |
| Gumroad (merchant of record) | 10% + $0.50 direct. 30% on Discover marketplace | | | 11.0% | | | https://gumroad.com/pricing (checked 2026-11-05) |

Percentages are derived. Stripe does not return processing fees on refunds. At $10k MRR, Stripe runs about $460 to $510 a
month and Paddle about $670 (derived). Annual billing cuts the fixed fee eleven times a year. Merchants of record cost more
but file sales tax and VAT.

## 6. CAC and channel economics by price band

Affordable CAC, derived at 80% gross margin (saas-finance research):

| Price | Churn used | 12-month cohort gross profit (max CAC for 12-month payback) | Max CAC at LTV:CAC 3 | Go-to-market it can afford |
|---|---|---|---|---|
| $10/month | 6.1% | $70 | $44 | Organic only: search, marketplaces, communities, virality |
| $50/month | 4% (assumed) | $387 | $333 | Self-serve plus content and tightly targeted paid search |
| $500/month | 2.2% | $4,260 | $6,060 | Light-touch or inside sales, demos, narrow outbound |
| $25k ACV | 0.78% | about $19,200 | $27,800 | Inside sales. Needs capital or a cheap channel |

Published reference points:

| Item | Figure | Source |
|---|---|---|
| Skok no-touch funnel | About $100 per customer ($0.50 click, 5% to trial, 10% to paid). Light to high touch $400 to $5,000 | https://www.forentrepreneurs.com/saas-metrics-2-definitions-2/ (checked 2026-11-04) |
| Janz "rabbits" (about $1k ACV) | "cold calling usually doesn't work at this ARPA level". Example CAC ceiling $675 | https://christophjanz.blogspot.com/2014/10/five-ways-to-build-100-million-business.html (checked 2026-11-04) |
| Cohen bid ceiling | Max CPC = ARPU / 25 (20-month life, CAC one fifth of LTV, 1% visitor to sale). 2013 ad prices | https://longform.asmartbear.com/bootstrapped-cpc/ (checked 2026-11-04) |
| Google Ads 2025 (U, vendor) | Average CPC $5.26 to $5.42. Business services about $6.85 CPC and about $104 a lead | https://searchengineland.com/google-ads-costs-rising-but-conversion-rates-improved-in-2025-477927 (checked 2026-11-04) |
| Paid ads at $29/month (derived) | $100 lead, 10% to 20% pay: $500 to $1,000 CAC, 17 to 34 months to pay back before churn. Fails | build-up research |
| Benchmarkit 2025 | New CAC ratio $2.00 of S&M per $1 new ARR, about 30-month payback (sales-led) | https://www.benchmarkit.ai/2025benchmarks (checked 2026-11-04) |
| Cold email (U, vendor) | Instantly 3.43% reply, top quartile 5.5%. Small campaigns under 50 recipients 5.8% vs 2.1% at 500+ (Belkins) | https://prospeo.io/s/cold-email-response-rate (checked 2026-11-04) |
| Affiliates (vendor) | 20% to 30% recurring commission typical | https://www.rewardful.com/articles/affiliate-commission-explained (checked 2026-11-04) |

Rule: a self-serve micro-SaaS holds itself to 12-month payback per paid channel. It has no investor to fund a longer gap.

## 7. Valuation multiples for small SaaS

| Source | Basis | Number | Bias | Use |
|---|---|---|---|---|
| Acquire.com, Jan 2026 report | Profit | Median 3.9x in 2024 and 2025. Average low-to-mid 4x. 81 days on market | Marketplace self-reporting | **Base case** (audit C7: replaces an older 4.3x (U)) |
| Acquire.com webinar, 136+ deals | Net income | 3.7x under $100k, 3.9x $100k to $1M. Standard range 3x to 5x | Same | Low case 3.0x |
| FE International | SDE | Under $2M value 5.0x to 7.0x. Over $2M 7x to 10x. Premium for 3+ years age. Outsourced ops add 0.5x to 0.75x | Broker paid by sellers | High case only |
| Empire Flippers (all business types) | Annual net profit | Typical 2.3x, premium 2.6x, distressed 1.1x. Older "36x" figures are monthly | Marketplace | Floor check |
| Flippa | Profit | 2x to 4x under $1M ARR | Broker, no method | |
| Quiet Light (U) | SDE | 3x to 5x. 3% monthly churn at 3.7x to 4.0x, 10% at 3.1x to 3.3x | Broker, page 403 | Churn direction only |
| SaaS Capital Index | Run-rate revenue, 63 public cos | 5.0x on 2026-10-31, decade-plus lows. Was 7.0x Jan 2025 | Public, large | Scale to about 3.4x ARR for bootstrapped private, only above about $1M ARR |
| Dealroom (ai-era research) | EV / next-year revenue | 2.1x to 2.2x median software | Different set and denominator (audit C18) | Name the index used |

Sources: https://blog.acquire.com/acquire-com-biannual-acquisition-multiples-report-jan-2026/,
https://blog.acquire.com/acquisition-multiples-report-2025-findings-webinar-recap/,
https://www.feinternational.com/blog/saas-metrics-value-saas-business, https://empireflippers.com/switching-to-annual-multiples/,
https://flippa.com/blog/saas-multiples-2025/, https://www.saas-capital.com/the-saas-capital-index/ (all checked 2026-11-04).

Rules: small SaaS sells on profit, not ARR. Monthly churn over 5% means use the low case. Owner hours over 20 a week means
no high case. Under 2 years old means base case at most. How buyers value seasonal or one-time revenue against MRR is not
verified. Small products can sell to strategic buyers on brand or audience (Florin Pop, $50k sale at $300 peak MRR,
self-reported, https://news.ycombinator.com/item?id=43156940, checked 2026-11-04), which tables do not capture.

Live comparable: SaasNiche listed for sale at $20,000, 7.9x run rate, MRR $210, 10 subscriptions
(https://trustmrr.com/startup/saasniche.md, checked 2026-11-05).

## 8. Seasonal tax products: price, revenue curve, repeat rate

Entry prices, per tax year unless stated (https://getdtax.com/pricing, https://coinledger.io/pricing,
https://tokentax.co/pricing, https://zenledger.io/pricing/, https://awaken.tax/pricing, all checked 2026-11-05):

| Vendor | Entry paid | Higher tiers | Pro tier | Refunds |
|---|---|---|---|---|
| DTax | Pro $49, unlimited tx. Free tier imports, exports need Pro | | CPA $499 for 10 clients ($49.90 each) | Not stated |
| CoinLedger | $49 (100 tx) | $99 (1,000), $199+ (3,000+) | Free pro suite, client pays | 14 days |
| TokenTax | $49 (100 tx) | $199, $1,999, $3,499 | Filing add-on unpriced | None |
| ZenLedger | $49 (100 tx) | $199, $399 | Tax Pro Prepared $2,800 a year | 14 day and 1 year both on page |
| Awaken | $0 (100 tx) | $99 (300), up to $999 | Full service from $3,000 | Not stated |
| Koinly (U) | $49 | $99, $199 | | |
| CoinTracker (U) | $59 | $199, $599, $1,999 | | |
| Whalefax | Free, Kalshi and Polymarket exports | | | |

Multi-year discount: 10% at TokenTax and ZenLedger. Tier driver is transaction count at 6 of 8 vendors.

Monthly sales curve, derived from IRS 2025 cumulative e-files
(https://www.irs.gov/newsroom/filing-season-statistics-for-week-ending-dec-26-2025, checked 2026-11-05):

| Month | Self-prepared (consumer default) | Tax professionals (CPA tier default) |
|---|---|---|
| Jan | 12.7% | 4.9% |
| Feb | 28.3% | 22.1% |
| Mar | 22.7% | 29.7% |
| Apr | 32.3% | 27.7% |
| May to Dec | 4.0% total | 15.6% total (extension season to Oct 15) |

Company filings (derived shares): H&R Block books 60.5% of revenue Jan to Mar and 90% Jan to Jun, and operates at a loss
in its first two fiscal quarters. TurboTax books about 82% Feb to Apr. Intuit ProTax books 43.8% Nov to Jan, before the
season, because firms buy licenses early (H&R Block and Intuit 8-Ks and 10-Ks at sec.gov, checked 2026-11-05).
Firm-software deadlines: Drake discount through November 30. ProSeries deferred payment enrollment by January 8, 2027
(https://www.drakesoftware.com/pricing/, https://accountants.intuit.com/proseries/pricing/, checked 2026-11-05).

Repeat purchase rate: no public number exists for any once-a-year tax tool.

| Evidence | Reading |
|---|---|
| TaxAct investor slide, March 2021 | Retention either 39% to 42% or 61% to 66%. Labels cannot be matched (https://www.sec.gov/Archives/edgar/data/1068875/000138713121004079/ex99-2.htm, checked 2026-11-05) |
| ChartMogul B2C median NRR | 49% |
| Default | 50%. Sensitivity 35% (use for pass/fail) and 65% |
| CPA license renewal default | 65% (ChartMogul top-quartile GRR under $50 a month) |

At $49 via Stripe ($47.28 net), $10k MRR-equivalent needs 2,538 sales a year. New buyers a season: 1,269 at 50% repeat,
1,650 at 35%, 888 at 65% (derived). Seasonal ceiling = new buyers a season / (1 - repeat rate).

## 9. Refunds and disputes

| Item | Figure | Source |
|---|---|---|
| Stripe dispute fee | $15 when received, never returned (outside Mexico). $15 more to counter, returned only if won | https://stripe.com/pricing, https://docs.stripe.com/disputes/how-disputes-work (checked 2026-11-05) |
| Dispute window | Cardholder typically 120 days. Seller has 7 to 21 days to respond | Same |
| Refund during dispute | Not allowed outside the dispute process | Same |
| Excessive line | Above 0.75% "excessive" (Stripe). Visa VAMP non-compliant 0.5%, excessive 1.5% and 1,500 count in the US. Mastercard 100 to 299 chargebacks and 1.5% to 2.99%, fines from $1,000 | https://docs.stripe.com/disputes/measuring, https://docs.stripe.com/disputes/monitoring-programs (checked 2026-11-05) |
| Lost dispute on a $49 sale | $64, or $79 if countered and lost (derived). One dispute costs more than one sale | Derived |
| Refund cost in a filing | H&R Block claims and refunds 0.73% of revenue, FY2025 | https://www.sec.gov/Archives/edgar/data/12659/000160529725000016/hrb-20250630.htm (checked 2026-11-05) |
| Model defaults | Refunds 1% of gross. Disputes 0.3% of charges (assumption, no primary rate found) | seasonal research |

Gotcha: dispute ratios are monthly. A seasonal seller with a few dozen charges in May to December crosses 0.75% on a
single dispute. Count floors protect a small seller from network fines, but Stripe reaches out on spikes earlier. A
yearly auto-renewal needs a reminder 7 days before the charge.

Common refund pattern: show results free, charge at export or filing, make that charge final (TurboTax waives refunds
after filing, https://turbotax.intuit.com/corp/guarantees/, checked 2026-11-05).

## 10. Failed payments

| Item | Figure | Source |
|---|---|---|
| Involuntary share of churn | Recurly: 30% at $10 to $25, 23% at $50 to $100, 16% at $100 to $250, 6% over $250 (vendor, period unclear). Churnkey: under $10 35%, $10 to $30 23%, $30 to $100 26%, $100 to $1,000 19% (vendor) | https://www.recurly.com/research/churn-rate-benchmarks, https://churnkey.co/blog/involuntary-churn-benchmarks (checked 2026-11-04) |
| Recovery | Stripe claims 55% (no method). Churnkey measured 51% with Stripe retries alone, 70% with all its methods (vendor). Third parties report 25% to 35% for B2C (U) | https://stripe.com/billing (checked 2026-11-04) |
| Recurly "annual" 3.22% churn | Not annual. Treat as monthly or ignore | audit and build-up research |

Default: plan to recover about half of failed payments with retries and dunning on from day one. Use 30% for B2C.
