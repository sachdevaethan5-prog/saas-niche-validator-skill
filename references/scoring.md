# Scoring a niche: the one decision procedure

Use this to turn a niche's evidence into a verdict: kill, insufficient evidence, validate further, or build.
Run the steps in order and stop at the first kill. Fill the scoring sheet at the end for every niche.

Recheck after 2027-05-05: facts in this file go stale. Recheck anything older than 6 months before relying on it in a verdict.

## What the backtest showed (read before scoring)

Backtest: 5 successes and 5 failures scored as of their launch dates (scoring-backtest, checked 2026-11-05). Ten cases,
scored by an agent who knew the outcomes, so this is a sanity check, not a validation.

| Finding | Number | Consequence for scoring |
|---|---|---|
| The 100-point score did not separate winners from failures | Successes averaged 49.2, failures 50.4. The 50-point cut would have killed 4 of 5 successes and 2 of 5 failures | Never treat the total alone as the verdict |
| Evidence caps punish successes | Successes rarely publish pre-launch evidence, so their criteria fall to E1 and cap at 2. Failures publish post-mortems with waitlists and paid betas. 3 of the 4 wrongly killed successes fell under 50 only for this reason | Use the "insufficient evidence" verdict below instead of Kill |
| Defensibility was the only part that separated them | All 5 successes scored 6 or more of 12 (mean 7.0). 4 of 5 failures scored under 6 (mean 4.4) | The defensibility cap is binding. Score it with care |
| Gates did real work | G2 correctly killed SaasNiche (Reddit data). It would also kill SoldComps (eBay data) unless licensed, after only 7 months of revenue | Gates run first. A gate kill on a live product can be a risk that has not hit yet |
| Late shocks are invisible at launch | GummySearch closed with no Reddit license (https://gummysearch.com/final-chapter, checked 2026-11-05). bankstatementconverter.com new subscribers fell from 191 a month to 45, January to August 2026, self-reported (https://bankstatementconverter.com/blog/posts/2026-08-28-business-is-dying/, checked 2026-11-05) | Re-score on a schedule, rerun G2 and G6 every time |
| Weights are untested | No framework has a tested numeric score (validation, checked 2026-11-04) | Weights stay a judgment until a masked backtest with dated evidence exists |

## Step 0. Inputs

- From the founder profile: weekly hours H, cash budget K0, domain access, channels already owned. Steps 4 and 5 cannot
  run without H and K0. Ask for them. Do not guess.
- Product shape: subscription, one-time, usage, or seasonal. It picks the formulas in Steps 1, 4 and 5.
- Planned price and, for one-time products, purchases per buyer per year.

## Evidence levels

Every criterion score cites its evidence and its level (validation, checked 2026-11-04).

| Level | What counts |
|---|---|
| E0 | No evidence, or only the agent's own reasoning |
| E1 | Desk inference: category size estimates, analogies. A survey "yes" counts at most as E1 |
| E2 | Public verbatim user voice, counted and linked (threads, reviews, posts with permalinks) |
| E3 | Public proof of spend: competitor pricing pages, verified revenue (TrustMRR), job posts, paid workarounds |
| E4 | Direct commitment from the target buyer: pre-order, deposit, LOI, paid pilot, or a scheduled next step with the decision maker |

Why commitments only: stated willingness to pay overstates actual payment, median ratio 1.35 with "severe positive
skewness" across 28 studies, mostly non-software goods (https://ideas.repec.org/a/kap/enreec/v30y2005i3p313-325.html, checked 2026-11-04).

## Step 1. Kill gates

Any gate kills the niche unless the founder overrides it in writing.

| Gate | Kill if | Basis |
|---|---|---|
| G1 No spend | No E3 evidence that anyone pays for any solution or paid workaround in the category | Market = a category where people already spend (Jackson, Cohen https://longform.asmartbear.com/customer-validation/, checked 2026-11-04) |
| G2 Platform hostage | Core value depends on one platform's API, data or marketplace AND (a) that platform has raised prices or cut off third parties before, or (b) the product reads its data in a way its terms bar without permission, AND there is no fallback or partner agreement | Apollo: Reddit priced its API at $12,000 per 50M requests, about $20M a year for Apollo (https://www.macrumors.com/2023/05/31/reddit-api-changes-pricing-apollo/, checked 2026-11-04). GummySearch closed with no Reddit license. eBay's User Agreement (effective 2026-06-28) bars scrapers without permission (https://www.ebay.com/help/policies/member-behaviour-policies/user-agreement?id=4259, checked 2026-11-05). Counter-case: Cloud Backup for Podio has run on one platform since 2014 as a self-reported authorized partner |
| G3 Regulated data at MVP | The MVP must store or transmit PHI, card numbers, money movement, taxpayer data (tax returns, W-2 and 1099 forms, SSNs or ITINs held for a preparer or taxpayer), or financial account access (bank or brokerage logins, access tokens, full account numbers), and the founder is solo with no written security plan | 16 CFR 314.2(h)(2)(viii) lists tax preparation services as financial institutions, 314.2(r) covers their service providers (https://www.law.cornell.edu/cfr/text/16/314.2, checked 2026-11-05). 26 U.S.C. 7216(a) (https://www.law.cornell.edu/uscode/text/26/7216, checked 2026-11-05). HHS: a cloud host storing PHI is a business associate (U, law firm summary) |
| G4 Consumer at micro price | Pure consumer buyer, ARPA_eq under $10 a month, and no viral or ad-free channel | Janz: consumers about $100+ a year, small businesses about $1k+ (http://christophjanz.blogspot.com/2014/10/five-ways-to-build-100-million-business.html, checked 2026-11-04). MicroConf averages: consumer about 5% monthly growth against SMB about 12% (https://www.startupsfortherestofus.com/episodes/episode-721-7-key-takeaways-from-the-2024-state-of-independent-saas-report, checked 2026-11-04) |
| G5 Math fails | Reachable buyers are fewer than 10 times the customers needed for $10k MRR. One-time: buyers needed per year for $120k a year, counted as yearly buyer flow (new exam takers, new filers each year), not the total stock | The 10x is a workflow assumption, not from a source. Tune it once real results exist |
| G6 Thin wrapper | The core job is one model capability, and a one-hour test shows a $20 chat plan does it well enough for this buyer | Writing, PDF chat, homework and slide tools lost revenue when the capability shipped in chat plans (ai-era, checked 2026-11-04). Rerun at every re-score |

Gate notes:
- G3 workflow choice, not from a source: the gate does not trip if the MVP processes files on the user's device and
  stores nothing identifying. Write that design into the spec and check it.
- G3 does not end at "no storage". Software used to prepare a tax return makes its seller a 7216 preparer anyway
  (Treas. Reg. 301.7216-1(b)(2)(i)(B), https://www.ecfr.gov/current/title-26/section-301.7216-1, checked 2026-11-05).
  That is a cost, scored in C8 and F4, not a gate.
- G3's list is narrower than the law. "Tax return information" includes "a taxpayer's name", the IRS acceptance or
  rejection of an e-filed return, and anything a prospect gives "but for the intention to engage" a preparer
  (301.7216-1(b)(3)(i), (A), (D), same eCFR page). Under the Safeguards Rule, "The fact that an individual is or has
  been one of your customers" is customer information (16 CFR 314.2). Treat client names tied to a tax firm, return
  status and prospect intake answers as G3 data (niche red team, tax-firm tools, checked 2026-11-05). Browser-only
  processing cannot rescue a design whose data must travel to another party, such as a prospect form sent to a firm.
- G4 for one-time products: ARPA_eq = price x purchases per year / 12. A $29 to $49 once-a-year product is $2.42 to
  $4.08 a month and trips G4 with a consumer buyer.
- G5 arithmetic: customers needed = $10,000 / ARPA. $10 needs 1,000, $29 needs 345, $99 needs 102, $299 needs 34
  (validation, checked 2026-11-04). Count members of named communities, directory listings, association counts and job
  titles. Total population is not reachable market.
- G6 test: take a real buyer input, run it through both $20 plans (Claude, ChatGPT) with one careful prompt, and check
  the output against a ground truth (the platform's own total, a hand calculation). If it passes for the typical
  buyer, G6 trips. If the paid tool's only edge is "checked and repeatable", G6 still trips unless no free tool gives
  that.

## Step 2. Weighted criteria (100 points)

Score each 0 to 5. Total = sum of (score / 5 x weight).

Caps:
- A criterion backed only by E0 or E1 cannot score above 2.
- C2 cannot score 5 without E4. So desk research alone tops out at 96, and a desk-only niche never reaches "build".
- C8 is scored from the founder profile plus a build estimate. No evidence cap.

| # | Criterion | Weight | To score above 2 | To score 5 | Also feeds in |
|---|---|---|---|---|---|
| C1 | Pain urgent and felt now | 15 | E2: counted verbatim complaints with permalinks, coded by theme | Many linked posts describe a recurring, costly pain in the buyer's words and people already try fixes, at E2, or E4 interview notes about specific past events | Incumbent fatigue (users call the incumbent dated or expensive) |
| C2 | Existing spend and willingness to pay | 20 | E3: competitor prices, verified revenue, paid workarounds. Per-season pricing pages count for one-time products (DTax $49 per tax year) | E3 plus at least one E4 commitment | Sell-now P is this score, not a second one |
| C3 | Buyer type and budget | 10 | E2 or E3: job titles, current tool spend, how competitors sell | B2B or prosumer, one person decides, pays by card, has a tool budget. 0 = consumer, student, or a committee sale | |
| C4 | Reachable market against the math | 15 | E3: counted buyers with links and the arithmetic shown | 30x or more the customers needed for $10k MRR, and a plausible $100k path | Locations x revenue per account |
| C5 | Channel you can reach cheaply | 10 | E2 named communities with activity counts, or E3 a competitor visibly winning through a channel | Same, plus the community's rules allow selling | Channel concentration (a trade show, body or distributor that reaches most buyers). Non-AI distribution is scored in D6, not here |
| C6 | Competition shape | 10 | E3 competitor prices and changelog dates plus E2 recent low-star reviews, counted | 2+ paid competitors prove demand, with recent repeated complaints. 0 = no paid alternative at all, or a dominant incumbent that serves the niche well | How often buyers switch (long cycles mean slow wins, low churn) |
| C7 | Price and ARPU potential | 10 | E3 competitor price points. Use ARPA_eq for one-time products | A plausible $50+ a month price tied to money the buyer saves or earns. 0 = under $10 a month | Retention by price. Outcome priced against labor is scored in D4 |
| C8 | Fit and build pain for a solo founder | 10 | Founder profile plus a build estimate | Under 200 hours, low support, domain access. 0 = needs a team, high uptime, sales calls or skills the founder lacks | Founder access to the trade |

Build estimate for C8 and M: CRUD 40 to 80 hours, integration product 100 to 250 hours, x2 for compliance controls
(build-stack, checked 2026-11-04). Charm, about $4k a month, shut after uptime needs overwhelmed three people and it cost
$175k to $200k (https://stackingthebricks.com/why-we-shut-down-charm-on-the-eve-of-public-launch-at-48kyear-and-growing/,
checked 2026-11-05). High-uptime real-time infrastructure means C8 = 1 at most.

### The insufficient evidence rule

If criteria worth more than half the weight (more than 50 of the 100 points) are capped at E0 or E1, a total under 50
means "insufficient evidence: collect E2 and E3". It does not mean Kill.

Why: in the backtest the evidence cap, not the weights, sank the successes. Their pre-launch evidence was never
published, so a capped score measures what is public, not the niche. This rule is a workflow choice. Retest it on the
next backtest.

Weight check: C1 15 + C2 20 + C4 15 = 50, which is exactly half and not "more than half". Add any one more capped
criterion to trigger the rule.

## Step 3. Defensibility cap (D, 0 to 12)

Score each item 0 to 2 (ai-era, checked 2026-11-04).

| # | Item | 2 looks like |
|---|---|---|
| D1 | System of record for something the customer cannot lose (records, money, compliance history) | The product holds the ledger or the core daily workflow |
| D2 | A vibe-coded internal build would be risky | Regulation, liability, outside parties or data volume make a weekend clone unsafe |
| D3 | Needs data a general model cannot get | Customer history, licensed content, industry benchmarks |
| D4 | Outcome can be counted and priced against labor | A finished unit of work replaces paid hours |
| D5 | Frontier labs and big horizontal agents clearly do not care about this niche | No lab or horizontal agent (Fin, Agentforce, Cowork) targets it |
| D6 | A distribution channel that does not rely on "AI" as the pitch | Trade body, distributor, in-person route, owned audience |

D under 6: the verdict is "validate further" at most, and the red team must name the moat or kill the niche.
Below 6 means the idea is likely a feature, not a business. In the backtest the three failures with revenue that scored
under 6 (SaasNiche, GummySearch, bankstatementconverter.com) were later hit by exactly platform data access and AI
substitution.

## Step 4. Financial screens

Run only on niches that pass the gates. Show inputs and arithmetic, never one headline number.

| Screen | Subscription | One-time | Seasonal |
|---|---|---|---|
| F1 Ceiling | C_max = n / m customers. Pass if n / m x P is at least $10k MRR on organic channels | Steady-state buyers B = N / (1 - r), N = new buyers a year, r = share of last season's buyers who buy again. Pass if B x price is at least $120k a year. For monthly formulas use m_eq = 1 - r^(1/12) | Use trailing 12-month revenue / 12, never a 30-day figure |
| F2 Paid CAC | 12-month cohort gross profit per customer = GP per month x (1 - (1-m)^12) / m, at least CAC per channel | First-purchase gross profit at least CAC, since the next purchase is a season away | Measure CAC inside the buying window |
| F3 Gross margin | At least 75% after payment fees and inference. An AI product under $50 a month fails by default | Same, per purchase | Same |
| F4 Cash | Max cash needed over 36 months plus 3 months of opex, within K0 | Same | Must also cover fixed costs through the longest off-season stretch |
| F5 Exit (report only, decides nothing) | SDE x 3.0 / 3.9 / 5 to 7, assumptions shown | Same | Same |

Defaults (saas-finance, checked 2026-11-04). Replace with the niche's own evidence when it exists.

| Input | Default | Source |
|---|---|---|
| Monthly logo churn m | Price under $25: 6.1%. $25 to $100: 4% (interpolated). $100 to $500: 3% (interpolated). Over $500: 2.2%. AI product under $50: 11.5% revenue churn. AI $50 to $249: 6.4% | ChartMogul 2022 and 2025 billing data, SaaS Capital 2025 |
| Payment fees | Stripe 2.9% + $0.30, +0.7% for Billing. Paddle 5% + $0.50. Stripe does not return fees on refunds | https://stripe.com/pricing, https://paddle.com/pricing |
| Hosting | Non-AI 5% of price. AI measured per niche, often 20% to 40% | SaaS Capital hosting median. AI range derived from Bessemer's 25% to 60% margins |
| Fixed costs F | $200 a month | Assumption |
| Conversion | 5% visitor to trial, 10% trial to paid | Skok's illustration, not a benchmark. Replace with a real test |
| Exit multiples | 3.0x low, 3.9x base (Acquire.com median 2024 and 2025), 5x to 7x high (FE, deals under $2M) | https://blog.acquire.com/acquire-com-biannual-acquisition-multiples-report-jan-2026/, https://www.feinternational.com/blog/saas-metrics-value-saas-business |
| Exit adjustments | Churn over 5% a month: low case. Owner hours over 20 a week: no high case. Under 2 years old: base at most | Direction from FE and Acquire.com. Thresholds are workflow choices |

Worked ceiling: 20 new customers a month at 6.1% churn caps at 328 customers, $3.3k MRR at $10. That product never
reaches $10k MRR without more acquisition.

## Scoring one-time and seasonal products

| Rule | Detail |
|---|---|
| Unit | Annualized revenue per buyer. ARPA_eq = price x purchases per year / 12 |
| Repeat rate r | Unsettled between two files. scoring-backtest: no default, run F1 at r = 0 and report the r needed to pass. seasonal-one-time-economics: default 0.50, sensitivity 0.35 and 0.65, an assumption with no public rate behind it. Do both: pass or fail on r = 0, report 0.35 / 0.50 / 0.65 |
| Reference points for r | Refined Listings self-reports an 18% repeat purchase rate (TrustMRR page, checked 2026-11-05). TaxAct's 2021 slide shows 39% to 42% or 61% to 66%, labels cannot be matched (seasonal-one-time-economics, checked 2026-11-05). No public repeat rate exists for any annual tax tool |
| One-off subscriptions | 21 of 42 people who cancelled bankstatementconverter.com said it was "for a one-off job", self-reported (https://bankstatementconverter.com/blog/posts/2026-09-21-why-are-people-canceling/, checked 2026-11-05). Score a subscription bought for a one-off job as a one-time sale |
| Volume needed | At $49 once a year, $10k MRR-equivalent is about 2,540 sales a year, about 1,270 new buyers a season at r = 0.50 (derived, seasonal-one-time-economics, checked 2026-11-05) |
| Small-ticket dispute cost | A $15 dispute fee is 31% of a $49 sale (derived, same file) |
| Snapshots lie | Peak-to-trough from verified data: Bteacher 17.7x (June 2026 $17,107 against December 2025 $969), Easy Moving Permits 3.1x (July $7,612 against October $2,460) (https://trustmrr.com/startup/bteacher, https://trustmrr.com/startup/easy-moving-permits, checked 2026-11-05). Mark a seasonal outcome "unclear" unless a full year is visible |
| Calendar check | The MVP must be live, and the C overlay measured, before the buying window opens. If today + build weeks lands after the window starts, M = 0 for this season |
| Tax-season shape | Self-prepared e-filed returns: 12.7% by January 31, 41.0% by February 28, 95.0% by April 18 (IRS 2025 statistics). H&R Block books 60.5% of revenue January to March (derived from filings, seasonal-one-time-economics, checked 2026-11-05) |

## Step 5. Sell-now overlay (0 to 20)

Runs only on niches at "validate further" or better. It ranks them and decides what to start now. Same 0 to 20 scale as
the old candidate files, so old scores stay comparable.

| Part | Scoring |
|---|---|
| M, MVP time | Weeks = (build hours x multipliers + 10 to 20 interview hours) / H. Up to 2 weeks = 5, 4 = 4, 6 = 3, 8 = 2, 12 = 1, more = 0. Calendar check applies |
| P, paying today | Equal to the C2 score. Not scored again |
| C, first 10 customers this month | 5 = the founder can put the offer in front of 30+ named buyers this month, in person or in a community whose rules allow it, while they are buying. 3 = a named channel, but the window or the rules are uncertain. 1 = only cold outreach or ads. 0 = window closed this season |
| E, room to grow | 5 = two or more follow-on products the buyer already pays for elsewhere (payments, payroll, texting), or money flows through the product. 3 = one credible follow-on or adjacent segment. 1 = none |

## Verdict

| Condition | Verdict | Next step |
|---|---|---|
| Any gate trips | Kill | Archive with the gate and its evidence. A fast kill is a good outcome |
| F4 fails | Kill, unless the founder raises K0 | Show the cash gap |
| Total under 50, at least half the weight at E2 or better | Kill | Archive with the reason |
| Total under 50, more than half the weight at E0 or E1 | Insufficient evidence | Collect E2 and E3 for the capped criteria, then re-score. Not a kill |
| 50 to 69, or 70+ without E4 on C2, or D under 6, or F1 or F3 failing with a price or channel fix available | Validate further, with the test | Walling's 20-hour stage: a landing page with a pricing step, 5 to 10 Mom Test conversations about past events, and an ask for a commitment. Run the G6 chat-plan test if not done. If D under 6, the red team names the moat or kills |
| 70+, E4 on C2, D at least 6, F1, F3 and F4 pass | Build MVP | Walling's 200-hour stage. Target Cohen's 10 committed buyers before scaling |
| Build MVP, and overlay M at least 4, C at least 3, E at least 2 | Build MVP now | Rank by overlay total |

Build always needs a real commitment from a target buyer. No desk score, however high, reaches it.

Walling's 2/20/200: about 2 hours per idea, about 20 hours to validate, about 200 hours to an MVP. His confidence:
10 to 20% after stage 1, 30 to 40% after stage 2, 50 to 70% after an MVP
(https://www.startupsfortherestofus.com/episodes/episode-706-2-20-200-validation-prior-art-and-designing-by-committee-a-rob-solo-adventure, checked 2026-11-04).

Report with every verdict:
- Base rate: in public, self-selected datasets about 5 to 15% of products pass $10k MRR, and the true share is likely
  lower. TrustMRR's distribution: 67.7% at $0 to $1k, 17.0% at $1k to $10k (https://trustmrr.com/stats, checked 2026-11-05).
- Confidence ceiling: 50 to 70% even after an MVP (Walling). No report reads as a forecast.

## Scoring sheet

Fill one per niche. Every evidence cell holds a link and a level.

```
NICHE: <name>                      SHAPE: subscription | one-time | usage | seasonal
DATE SCORED: <YYYY-MM-DD>          RE-SCORE BY: <date>
FOUNDER INPUTS: H = <hours/week>   K0 = <$>   access: <...>
PRICE: <$ and unit>                ARPA_eq: <$ / month>   purchases per year: <n>

STEP 1 GATES            result (pass/trip)   evidence (link, level)
  G1 No spend           ...                  ...
  G2 Platform hostage   ...                  terms read: <url>
  G3 Regulated data     ...                  data the MVP stores: <...>
  G4 Consumer micro     ...                  ARPA_eq: <...>
  G5 Math               ...                  needed <n> x 10 = <n>, reachable <n> (<counts, links>)
  G6 Thin wrapper       ...                  chat-plan test: <input, result, date>

STEP 2 CRITERIA         score 0-5   level   points   evidence
  C1 Pain (15)          .           E.      .        ...
  C2 Spend (20)         .           E.      .        ...
  C3 Buyer (10)         .           E.      .        ...
  C4 Reach (15)         .           E.      .        ...
  C5 Channel (10)       .           E.      .        ...
  C6 Competition (10)   .           E.      .        ...
  C7 Price (10)         .           E.      .        ...
  C8 Fit/build (10)     .           n/a     .        build hours: <n> x <multiplier>
  TOTAL                                     <n>/100
  Weight at E0/E1: <n>/100  -> insufficient-evidence rule applies? yes/no

STEP 3 DEFENSIBILITY    D1 . D2 . D3 . D4 . D5 . D6 .   D = <n>/12   moat named: <...>

STEP 4 FINANCE          inputs: n or N <...>, m or r <...>, P <...>, CAC <...>
  F1 Ceiling            pass/fail   <arithmetic>   (one-time: r = 0 result, then 0.35/0.50/0.65)
  F2 Paid CAC           pass/fail/n.a.
  F3 Gross margin       pass/fail   <%>
  F4 Cash               pass/fail   needed <$> vs K0 <$>
  F5 Exit               low/base/high <$>, assumptions <...>

STEP 5 OVERLAY          M . (weeks <n>, window opens <date>)  P . (= C2)  C .  E .   total <n>/20

VERDICT: Kill | Insufficient evidence | Validate further | Build MVP | Build MVP now
REASON (one line): ...
NEXT TEST: ...                      KILL TRIGGER FOR NEXT RE-SCORE: ...
BASE RATE: 5 to 15% pass $10k MRR (self-selected). CONFIDENCE CEILING: 50 to 70% after MVP.
```
