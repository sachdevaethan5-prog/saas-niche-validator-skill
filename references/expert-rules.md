# Expert rules: what SaaS practitioners agree on, where they split, and how their advice fails

Use this to check a niche verdict against the practitioner canon, to know how much weight each rule deserves, and to
spot advice that does not transfer to a small bootstrapped niche product.

Recheck after: facts here go stale (sources read 2026-11-04 via research/expert-canon.md, dates in rules are publication dates). Recheck anything older than 6 months before relying on it in a verdict.

Tags: **[E]** evidence-backed (data beyond one anecdote, or a math identity). **[O]** widely held opinion (several
independent experts, little data). **[C]** contested (credible experts or data disagree). (U) = seen only at a
secondary source.

## How to use the tags in a verdict

- An [E] rule can decide a gate or a score on its own.
- An [O] rule is a default. Override it only with niche evidence, and say so in the verdict.
- A [C] rule must never decide a verdict alone. Show both sides (section 2) and let niche evidence pick.
- Discount any rule whose source sells that model (section 3, failure mode 5).

## 1. Consolidated rules

### Pricing

| # | Rule | Tag | Source |
|---|---|---|---|
| 1 | Choose the price band before the product. It decides channel, support and customer count. At $100/mo, 200 to 300 customers make a bootstrapper profitable. At $10/mo you need about 8,000 for $1M a year. $1,000/mo brings approval processes and a sales force | O, arithmetic-backed | Cohen, https://longform.asmartbear.com/pricing-determines-your-business-model/ (2014-11-05). Janz, https://christophjanz.blogspot.com/2014/10/five-ways-to-build-100-million-business.html (2014-10-05) |
| 2 | Charge more than feels comfortable. Low-price customers churn more, demand more and value less. In one A/B test trials fell but revenue per visitor rose from about $0.19 to $0.41 | E, weak (one test plus correlational surveys) | patio11, https://www.kalzumeus.com/2012/08/13/doubling-saas-revenue/ (2012-08-13), https://www.kalzumeus.com/2012/09/21/ramit-sethi-and-patrick-mckenzie-on-why-your-customers-would-be-happier-if-you-charged-more/ |
| 3 | Price on a metric the buyer's business cares about, in 3 or 4 tiers, not per unit. Repackage before nudging prices by about $10 | O | patio11 2012, same URL |
| 4 | Pitch growth, not savings. Cohen's example supports about 8x the price ($40,000 vs $5,000 a month) when pitched as more leads (illustration, not data) | O | https://longform.asmartbear.com/more-value-not-save-money/ (2018-06-05) |
| 5 | Raise prices openly with a short notice window, grandfather selectively | O | Cohen, https://blog.asmartbear.com/how-do-i-raise-prices/ (2012-08-28) |
| 6 | Be cheaper and simpler than the incumbent, not cheap in absolute terms. The bootstrapper sweet spot is still near $100/mo | O | Cohen, https://longform.asmartbear.com/startup-beats-incumbent/ (2024-02-25). Christensen low-end foothold (U) |
| 7 | Typical low-touch prices: about $10 B2C, $20 to $500 B2B. Monthly churn of 10%+ in low-touch SaaS is "evidence of very poor product-market fit" | O, churn math sound | patio11, https://stripe.com/guides/atlas/business-of-saas (undated) |

### Trials, freemium, lifetime deals

| # | Rule | Tag | Source |
|---|---|---|---|
| 8 | For niche B2B, use a paid-conversion trial, not freemium. Freemium converts about 2% to 4% and needs tens of millions of users or network effects | E, correlational | Tunguz, https://tomtunguz.com/the-freemium-game-plan/ (2012-08-21). Goodman, https://businessofsoftware.org/2012/10/gail-goodman-the-long-slow-saas-ramp-of-death/. MicroConf 2024 below |
| 9 | Require a card on the trial | C | For: patio11 (Atlas), MicroConf 2024 growth. Against: MicroConf 2024 LTV |
| 10 | Lifetime deals are a net positive | C, thin evidence (founder anecdotes only, U) | Indie Hackers and r/SaaS posts via search. Primary post returned 403 |

MicroConf 2024 State of Independent SaaS, from https://www.startupsfortherestofus.com/episodes/episode-721-7-key-takeaways-from-the-2024-state-of-independent-saas-report (2024-07-09):

| Model | Avg monthly growth | Avg monthly churn | LTV |
|---|---|---|---|
| Free trial, card required | 14% | 5.5% | $3.6K |
| Free trial, no card | about 7.6% to 8% | 6.34% | $6.5K |
| Free plan / freemium | about 10% | about 11% | about $3K |

Also: average monthly growth by market, enterprise about 26%, SMB 12%, consumer 5%, government 1.75%. Solo founders
about 17% a month. Self-reported, correlational, not size-weighted. Sample size is unsettled: 469 (founder pages) vs
"just under 700" (podcast), and the under-$1k-MRR share 28% vs 17.7% (audit-wave1.md C15). The report is behind a
form and was not read.

### Validation and product-market fit

| # | Rule | Tag | Source |
|---|---|---|---|
| 11 | The only validation is a promise of money from strangers: about 10 unaffiliated payers who stay. Discount friends, family and other founders. WP Engine had 30 people say they would pay $50/mo before it existed | O | Cohen, https://longform.asmartbear.com/customer-validation/ (2010-08-09). Lemkin, https://www.saastr.com/if-you-have-10-unaffiliated-customers-in-saas-you-have-something/ (about 2013-01-09). Levels, https://lexfridman.com/pieter-levels-transcript/ |
| 12 | Test the riskiest unknown first, usually acquisition or willingness to pay, before code | O | Cohen 2010, same URL |
| 13 | PMF check: 40%+ "very disappointed" (Sean Ellis, from nearly 100 startups), a retention curve that flattens, and more than 50% of new accounts organic. Narrowing to the segment that loves you raises the score (Superhuman 22% to 33% by narrowing alone) | E, from venture-backed startups | https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit/ (2018-11-12), https://www.lennysnewsletter.com/p/how-to-know-if-youve-got-productmarket (2020-01-28) |
| 14 | Most buyers decide in the first session ("within two hours of signup"), so first-run experience matters most | E from one product in 2009, dated | patio11, https://www.kalzumeus.com/2009/09/05/desktop-aps-versus-web-apps/ |

### Churn and growth ceilings

| # | Rule | Tag | Source |
|---|---|---|---|
| 15 | Max MRR = new MRR per month / monthly churn. $1,000 new MRR at 5% churn tops out near $20,000. Halve churn and the ceiling doubles, so fix churn before buying growth | E, math identity | Cohen, https://longform.asmartbear.com/max-mrr/ (2025-07-27) |
| 16 | SMB SaaS carries about 3% a month inherent churn. Above 5% is dangerous, 10%+ means no PMF. Lenny: B2B SMB good 2.5% to 5%, great under 1.5%. Tunguz: SMB 3% to 7%, mid-market 1% to 2%, enterprise 0.5% to 1% | E, convergent benchmarks with mixed definitions (logo vs revenue churn) | https://www.saastr.com/inherent-churn-vs-fixable-churn, https://www.lennysnewsletter.com/p/monthly-churn-benchmarks (2022-02-08), https://tomtunguz.com/saas-innovators-dilemma/ (2015-04-09) |
| 17 | Low-ACV SMB products reach 100% NRR only by moving somewhat upmarket or becoming the customer's operating system (HubSpot, Mangomint, Toast) | O | Lemkin (same SaaStr URL), Tunguz 2015 |
| 18 | Lenny retention: SMB/mid-market 6-month user retention good about 60%, great about 80%. SMB NRR good about 90%, great about 110% | O, expert synthesis | https://www.lennysnewsletter.com/p/what-is-good-retention-issue-29 (2020-06-09) |
| 19 | Bootstrapped bid ceiling: max CPC = ARPU / 25 (assumes 5% churn, CAC one fifth of LTV, 1% visit-to-sale). Low-LTV products ($10 to $15) cannot fund paid ads, $150+ LTV can | O, rule of thumb with dated 2013 ad prices | Cohen, https://longform.asmartbear.com/bootstrapped-cpc/ (2013-04-29). Walling, https://microconf.com/latest/the-stairstep-approach-to-bootstrapping |

### Ideas and niches

| # | Rule | Tag | Source |
|---|---|---|---|
| 20 | Start with one concrete ideal customer and narrow, deep demand ("narrow and deep, like a well"). Avoid made-up "sitcom" ideas | O | PG, https://paulgraham.com/startupideas.html (Nov 2012). Cohen, https://longform.asmartbear.com/icp-ideal-customer-persona/ (2024-01-07) |
| 21 | Whether the niche must widen later | C | Cohen "seek large markets", Lemkin, Tunguz, against Intuit and Xero and many small profitable niches |
| 22 | Look where the work is tedious. Schlep-heavy problems have less competition | O | PG, https://paulgraham.com/schlep.html (Jan 2012) |
| 23 | Scratch your own itch | C | For: PG, https://paulgraham.com/organic.html (Apr 2010), Levels 2014. Against: Cohen 2010 |
| 24 | Sell to businesses, ideally profit centers ("Add revenue. Reduce costs."). Consumer averaged 5% monthly growth vs SMB 12% | E, correlational | patio11, https://www.kalzumeus.com/2011/10/28/dont-call-yourself-a-programmer/. MicroConf 2024 |

### Positioning and competition

| # | Rule | Tag | Source |
|---|---|---|---|
| 25 | Position against what the customer would do without you, often nothing. Use an existing category. Ignore phantom competitors you never meet in deals | O (consultant who sells positioning) | Dunford, https://www.aprildunford.com/post/a-quickstart-guide-to-positioning (2021-03-15) |
| 26 | A switch happens only when push plus pull beats anxiety plus habit. Habit is the most overlooked force. Adding features can raise anxiety. Interview real switchers on their purchase timeline | O, method not a tested model | Moesta, https://jobstobedone.org/radio/pull-and-anxiety/, https://jobstobedone.org/radio/forces-friday-habit-of-the-present/ |
| 27 | Segment by job, not persona (Intercom split one product into four after 45 interviews) | O, one company's case | https://www.intercom.com/blog/videos/marketing-the-job-to-be-done/ (2016-01-21) |
| 28 | Beat incumbents where they will not follow: niches too small to move their revenue (about 10%), worse-but-unique products, lighter and cheaper, founder-led support, non-zero-sum channels, skip enterprise compliance until asked. Early on the only durable edge is counter-positioning or an asset you control | O | Cohen, https://longform.asmartbear.com/worse-but-unique/ (2023-08-27), 2024-02-25. Helmer 7 Powers (U) |

### Channels and growth

| # | Rule | Tag | Source |
|---|---|---|---|
| 29 | Go deep on one channel you already use. No silver bullets: Constant Contact took $21M and 13,000 customers to profitability | O | Cohen, https://longform.asmartbear.com/one-channel/ (2014-12-09). Goodman 2012 |
| 30 | Recruit the first users by hand, delight them, start in a contained market, do not count on a launch | O | PG, https://paulgraham.com/ds.html (Jul 2013) |
| 31 | Build an audience first | C | For: Kahl (U), Levels, Lou, Postma. Against: Walling (https://indiebites.com/97, 2023-10-13, chapter title only), Lemkin's unaffiliated rule |
| 32 | Expect a long, slow ramp. Atlassian, Qualtrics and Mailchimp took 3 to 4 extra years to traction. Do not judge a bootstrapper on a VC timeline | O | https://www.saastr.com/how-hard-is-to-build-saas-from-zero-to-100k-mrr-without-investors/, Goodman 2012 |

### Strategy and path

| # | Rule | Tag | Source |
|---|---|---|---|
| 33 | Climb the stair step: a small one-time product inside an ecosystem first (WordPress, Shopify), then standalone SaaS | C | For: Walling, https://microconf.com/latest/the-stairstep-approach-to-bootstrapping (2015). Against: platform risk (Thompson inference) |
| 34 | Many cheap, time-boxed bets, then focus on the one that pulls. Expect about a 5% hit rate (Levels 4 of 70+, U. Lou 3 of 43 earn real money, self-reported) | C on bet count, O on "then focus" | https://marclou.com (read 2026-11-04), https://hackernoon.com/the-45percent-success-story-lessons-from-70-projects (U) |
| 35 | Keep the stack boring ("PHP and jQuery, yes, and SQLite") and the product able to run without you for a week | O | Levels, https://lexfridman.com/pieter-levels-transcript/. Postma, https://share.transistor.fm/s/1fbba06a (2023-08-09) |
| 36 | Buy a profitable niche SaaS instead of building | C, vendor-biased | Gazdecki (runs Acquire.com), https://www.entrepreneur.com/growing-a-business/7-examples-of-when-you-should-acquire-a-startup-rather-than/376929 (2021-07-26). See build-and-risk.md section 10 |
| 37 | Revenue arithmetic: $100M a year is 1,000 customers at $100K, 10,000 at $10K, 100,000 at $1K or 1M at $100. The cheapest tiers need virality. Scale down for bootstrappers: $1M a year is 1,000 customers at $1K | E, arithmetic | Janz 2014, same URL as rule 1 |

## 2. The real disagreements

| Question | Side A | Side B | What the evidence says | Workable rule |
|---|---|---|---|---|
| Audience first vs product first | Kahl's Embedded Entrepreneur (U). Levels, Lou, Postma credit building in public on X | Walling: audience-first is "dumb for SaaS" (chapter title, argument paywalled). Lemkin counts only unaffiliated customers. Lenny's first-10-B2B research leans on networks and outreach (U) | No study compares them. Audience-first winners mostly sell to their own audience (founders, creators) | Use one channel you already have (Cohen 2014). Even without an audience, a few hundred contacts can give introductions (Walling ep. 711) |
| Freemium vs paid trial | Freemium works with network effects and a huge funnel (Tunguz's own conditions) | Cohen, Tunguz, Goodman, MicroConf 2024 (free plans about 11% churn vs 5.5%) | Mostly settled for small niche B2B: paid trial | Paid trial. Freemium only with a funnel in the millions |
| Card on the trial | patio11: card nets more paying customers until activation is strong. MicroConf: card trials grow 14% vs about 8% | MicroConf: no-card trials have about 1.8x the LTV ($6.5K vs $3.6K) | Same survey points both ways. OpenView "trials convert 2x freemium" not traceable (U) | Treat as a test, not a rule. Record which denominator any trial benchmark uses |
| Niche down, then widen? | Start narrow (PG, Cohen's "Carol") | Cohen "seek large markets". Lemkin: move upmarket or become the OS. Tunguz: move upmarket once churn bites. Walling: price matters more than horizontal vs vertical | Agreed on the start, split on the end | A niche that cannot raise price or widen footprint per customer stalls at the Max MRR ceiling (rule 15) |
| Lifetime deals | Founders report $200K in 60 days (Octolens), $990K on AppSumo and would repeat (all U) | patio11 on cheap pricing, Cohen's Max MRR. Reports of a "sugar rush" then regret, lower NPS among LTD buyers (U) | No primary data read | Do not plan on LTDs. SaasNiche's $149 LTD buyers are a liability in its sale (build-and-risk.md) |
| Charge more vs be the cheap option | patio11, Cohen, Walling | Cohen's "lighter, cheaper", Christensen low-end foothold | Mostly reconciled | Cheaper than the incumbent, not cheap in absolute terms |
| Scratch your own itch | PG 2010, Levels 2014 | Cohen: "founders are by definition not typical customers" (paraphrase) | Contested | Your itch is a fine source of ideas. 10 strangers' money is the test |
| Many bets vs one focused bet | Levels (about a month per project), Lou | Cohen one channel, Walling "abandoning what already works", Lemkin "give it 24 months" | Partly reconciled by the stair step | Cheap time-boxed bets until one pulls, then go all in. Month-long bets suit cheap consumer tools. B2B needs about 2 years, since sales cycles alone take months |
| Ecosystem start vs platform risk | Walling: built-in discovery in app stores | Thompson: aggregators commoditize suppliers (applied to niches is an inference, not his claim) | Contested | Ecosystem start is fine if the founder owns the customer list and could leave |

## 3. Known failure modes of expert advice

1. **Survivorship.** Visible indie winners report about 5% hit rates (Levels, U) or 3 of 43 (Lou, self-reported).
   Lemkin's lessons come from companies that reached his portfolio. MicroConf surveys only revenue-generating companies.
   Do not read a famous founder's playbook as a base rate.
2. **Audience confound.** The top earners of the most-followed indie founders sell to founders (ShipFast, DataFast,
   TrustMRR, Welsh's courses). Their tactics may work because of who follows them. Discount them when the buyer is a
   bike shop owner or a tax preparer.
3. **Dated advice.** patio11's 2009 conversion figures and Cohen's 2013 CPC rule assume the old ad market. City-page
   programmatic SEO is what Google's scaled content abuse policy targets ("many pages are generated for the primary
   purpose of manipulating Search rankings", https://developers.google.com/search/blog/2024/03/core-update-spam-policies,
   2024-03-05). The stair step's ecosystem start carries platform risk.
4. **VC rules applied to bootstrappers.** Lemkin's milestones, Janz's $100M arithmetic, Lenny's benchmarks, Superhuman's
   PMF engine and 7 Powers are calibrated for venture outcomes. Bootstrapped companies take 3 to 4 years longer by
   Lemkin's own account, so a VC timeline makes them look like failures.
5. **Sellers selling their own model.** Gazdecki (acquisition marketplace) says buy. Lou (boilerplate) says ship fast.
   Kahl and Welsh (books, courses) say build an audience. Dunford sells positioning work. Walling's TinySeed funds
   bootstrapped SaaS. Each may be right, but each is selling what they recommend.
6. **Anecdote stated as law.** patio11's strongest pricing number is one A/B test at one company. Cohen's 8x and 10x
   figures are illustrations. The four forces are a method, not a tested model.
7. **Benchmarks that only look alike.** Churn bands agree loosely (Lemkin about 3%, Lenny 2.5% to 5%, Tunguz 3% to 7%,
   Cohen above 5% dangerous, patio11 10%+ no PMF) but mix logo and revenue churn and different company sizes. Trial
   conversion benchmarks use different denominators and cannot be merged (audit C8).

## 4. Not verified (do not cite as settled)

- Walling's "sliding scale of awesome": no source found, possibly misremembered.
- Levels' "4 of 70+" and 5% hit rate (tweet not read). Kahl's argument (summaries only). Walling's audience-first
  reasoning (paywalled). Helmer's 7 Powers wording and Christensen's 2015 HBR definitions (secondary only).
- Lemkin's "give it 24 months" reasoning (title only). Tony Dinh's revenue and $20K+ compliance spend (U).
- OpenView freemium vs trial figures (about 14% vs 7%, U). All lifetime-deal founder accounts (U).
- Practitioner pushback in user voice on "charge more", "audience first" and LTDs was never coded. Run that pass before
  leaning on rules 2, 31 or 10.
