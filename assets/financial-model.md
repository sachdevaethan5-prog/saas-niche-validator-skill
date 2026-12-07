# Financial model: [NICHE NAME]

Use this to model one niche: copy this file per niche, replace every `[FILL: ...]` with the niche's own evidence, and keep
or replace each default with its source. Pick one mode: subscription (sections 1 to 4) or seasonal one-time (section 5).
Add the multi-client tier (section 6) in either mode when firms or pros buy for several clients.

Recheck after: facts in this file go stale. Recheck any default older than 6 months before relying on it in a verdict.

Labels: (U) seen only at a secondary source. Derived = arithmetic on cited inputs. Assumption = a workflow choice with no
source. Every number you change must carry its own source and "(checked YYYY-MM-DD)".

- Niche: [FILL: who exactly, business type, size, region]
- Mode: [FILL: subscription / seasonal one-time / both]
- Model start month: [FILL: month 1 of the simulation. Seasonal default is January of the first sales season]
- Filled on: [FILL: YYYY-MM-DD]

## 1. Inputs (subscription mode)

| Input | Symbol | Default | Niche value | Basis of default |
|---|---|---|---|---|
| Price per customer per month | P | none | [FILL: from competitor pricing pages, with URLs] | Measured per niche |
| Share on annual plans | a | 0.3 | [FILL] | Assumption |
| Annual discount | d | 0.15 | [FILL] | FE International: annual plans typically 10% to 20% below monthly (checked 2026-11-04) |
| Monthly logo churn | m | Under $25: 6.1%. $25 to $100: 4% (interpolated). $100 to $500: 3% (interpolated). Over $500: 2.2%. ACV $5k+: 0.8%. AI under $50: 11.5%. AI $50 to $249: 6.4% | [FILL] | ChartMogul https://chartmogul.com/blog/good-customer-churn-rate/ and https://chartmogul.com/reports/saas-retention-the-ai-churn-wave/, SaaS Capital 2025 PDF (checked 2026-11-04). Under $300k ARR median is 6.5%, so use the higher figure for a new product |
| Monthly net expansion, % of MRR | e | 0% under $50/mo. 0.3% at $500/mo. 0.5% at ACV $5k+ | [FILL] | Assumption kept below SaaS Capital NRR medians. Keep 0 unless seats or usage |
| Monthly targeted visitors by channel | V_i | none | [FILL: per channel, with the count's source] | Measured per niche |
| Visitor to paying customer | c | 1.3% (13 payers per 1,000 visitors) | [FILL] | First Page Sage, card and no-card trials both, agency data https://firstpagesage.com/seo-blog/conversion-rate-benchmarks/ (checked 2026-11-04). Skok's 5% x 10% = 0.5% is illustrative only |
| Paid budget per channel per month | B_j | $0 until organic CAC is known | [FILL] | Workflow rule |
| Paid CAC per channel | CAC_j | Floor $100 for a no-touch web funnel | [FILL: from ad-cost data] | Skok https://www.forentrepreneurs.com/saas-metrics-2-definitions-2/ (checked 2026-11-04) |
| Payment fee | f_pct, f_fixed | Stripe 2.9% + $0.30, +0.7% Billing, +0.5% Tax. Paddle 5% + $0.50 | [FILL: processor] | https://stripe.com/pricing, https://www.paddle.com/pricing (checked 2026-11-04) |
| Hosting and inference per customer per month | h | Non-AI 5% of P. AI: measure, often 20% to 40% of P | [FILL] | SaaS Capital hosting median 5%. AI range derived from Bessemer's 25% to 60% gross margins (checked 2026-11-04) |
| Support cost per customer per month | s | $0 solo, else 9% of P | [FILL] | SaaS Capital support median 9% (checked 2026-11-04) |
| Fixed monthly costs | F | $200 | [FILL: tools list] | Assumption. Build-up research prices tools at $20 to $70/mo before 10 customers, $50 to $150 at $1k MRR, $150 to $500 at $10k MRR |
| Founder pay drawn | W | $0 | [FILL] | Assumption. Added back in SDE |
| Starting cash | K0 | none | [FILL: from founder profile] | Founder input |

## 2. Monthly loop (t = 1 to 36)

```
new_t     = sum_i( V_i,t * c ) + sum_j( B_j / CAC_j )
cust_t    = cust_(t-1) * (1 - m) + new_t
P_eff     = P * (1 - a*d)
MRR_t     = MRR_(t-1) * (1 - m + e) + new_t * P_eff
charges_t = cust_t * (1 - a) + cust_t * a / 12
fees_t    = MRR_t * f_pct + charges_t * f_fixed
COGS_t    = fees_t + cust_t * (h + s)
GP_t      = MRR_t - COGS_t
opex_t    = F + W + sum_j(B_j)
net_t     = GP_t - opex_t
cash_t    = cash_(t-1) + net_t      # cash_0 = K0. For cash timing, add a * new_t * P_eff * 11 in the month of an annual sale
```

## 3. Outputs and closed-form checks

| Output | Formula | Niche result |
|---|---|---|
| Customer ceiling | C_max = n / m, n = steady new customers a month | [FILL] |
| MRR ceiling | C_max * P_eff | [FILL] |
| Customers needed | target MRR / P_eff. At $29: 345 for $10k. At $99: 102 | $1k: [FILL] $10k: [FILL] |
| Months to a customer target C* | t = ln(1 - C* * m / n) / ln(1 - m), only if C* < n / m, else "never" | $1k: [FILL] $10k: [FILL] |
| Break-even customers | (F + W + sum B_j) / (GP per customer per month) | [FILL] |
| Break-even month | first t where net_t >= 0 and stays there | [FILL] |
| Cash needed | max over t of (K0 - cash_t), floored at 0, plus 3 months of opex as buffer | [FILL] |
| 12-month cohort gross profit per customer | GP per customer per month * (1 - (1 - m)^12) / m | [FILL] |
| LTV (ceiling only, never a spend input) | GP per customer per month / m, capped at 60 months | [FILL] |
| SDE (annual, month 36) | 12 * (GP_36 - F - sum B_j), with W added back | [FILL] |
| Exit value low / base / high | SDE x 3.0 / 3.9 / 5.0 to 7.0 | [FILL] |
| ARR cross-check (only above about $1M ARR) | ARR x 0.69 x current SaaS Capital Index (5.0x on 2026-10-31, so about 3.4x) | [FILL or n/a] |

Worked check: 20 new a month at 6.1% churn caps at 328 customers, $3.3k MRR at $10. At $50, 20 new a month and 4% churn,
200 customers ($10k MRR) takes about 12.5 months (derived, saas-finance research).

Exit sources: Acquire.com median 3.9x profit 2024 and 2025, range 3x to 5x
(https://blog.acquire.com/acquire-com-biannual-acquisition-multiples-report-jan-2026/). FE International 5x to 7x SDE
under $2M, broker (https://www.feinternational.com/blog/saas-metrics-value-saas-business). SaaS Capital Index
(https://www.saas-capital.com/the-saas-capital-index/). All checked 2026-11-04.

Exit adjustments: monthly churn over 5%, use the low case. Owner hours over 20 a week, no high case. Under 2 years old,
base case at most. Seasonal or one-time revenue: multiples above are for recurring revenue, so state that the exit range
is unverified for this mode.

## 4. Pass/fail screens (subscription)

| # | Screen | Pass if | Result |
|---|---|---|---|
| S1 | MRR ceiling on organic channels | n / m x P_eff >= $10k, or a paid channel passes S2, or a higher price | [FILL] |
| S2 | Paid channel payback | 12-month cohort gross profit per customer >= CAC_j for every paid channel | [FILL] |
| S3 | Gross margin | >= 75% after fees and inference. AI under $50/mo fails by default | [FILL] |
| S4 | Cash | Cash needed within the founder's stated budget | [FILL] |
| S5 | Exit | Base-case exit at month 36 shown with its assumptions, never one headline number | [FILL] |

## 5. Seasonal one-time mode (per tax year or per season)

Use when buyers pay once a season. Time step stays monthly for 36 months. Fixed costs run all 12 months.

### Added inputs

| Input | Symbol | Default | Niche value | Basis of default |
|---|---|---|---|---|
| Consumer price per season | P1 | $49 | [FILL] | Entry tier at DTax, CoinLedger, TokenTax, ZenLedger (https://getdtax.com/pricing, https://coinledger.io/pricing, https://tokentax.co/pricing, https://zenledger.io/pricing/, checked 2026-11-05) |
| Upgrade share and price | u, P_up | u = 0, P_up = $99 | [FILL: share of real exports over the tier limit] | CoinLedger steps $49 to $99 at 100 transactions (checked 2026-11-05) |
| New buyers per season | N | none | [FILL: sum of season visitors x c, by channel] | Measured per niche |
| Repeat rate | r | 0.50. Sensitivity 0.35 and 0.65 | [FILL] | Assumption between ChartMogul B2C NRR 49% and a TaxAct slide reading of 61% to 66%. No public rate exists (https://www.sec.gov/Archives/edgar/data/1068875/000138713121004079/ex99-2.htm, checked 2026-11-05) |
| Back-year purchases per new buyer | b | 0 | [FILL] | No evidence. Raise only from real requests |
| Multi-year discount | d_my | 0.10 if offered | [FILL] | TokenTax, ZenLedger (checked 2026-11-05) |
| Monthly sales curve | s_m | Jan 0.127, Feb 0.283, Mar 0.227, Apr 0.323, May to Sep 0.004 each, Oct 0.016, Nov 0.002, Dec 0.002 | [FILL: niche's own buying calendar if not tax] | IRS 2025 self-prepared e-files, derived (https://www.irs.gov/newsroom/filing-season-statistics-for-week-ending-dec-26-2025, checked 2026-11-05). May to Dec split is an assumption |
| Purchase lead before filing | L | 0 months | [FILL] | Assumption. Shift s_m earlier if buyers buy ahead |
| Refund rate | q | 0.01 of gross | [FILL] | H&R Block claims and refunds 0.73% of revenue, rounded up (sec.gov 10-K FY2025, checked 2026-11-05) |
| Dispute rate per charge | k | 0.003 | [FILL] | Assumption, under half of Stripe's 0.75% "excessive" line |
| Dispute cost | D_fee | $15 plus the sale, $15 more if countered and lost | | https://stripe.com/pricing (checked 2026-11-05) |
| Payment fee | f_pct, f_fixed | Stripe 2.9% + $0.30 (+0.5% Tax). Lemon Squeezy 5% + $0.50. Gumroad 10% + $0.50 | [FILL] | https://www.lemonsqueezy.com/pricing, https://gumroad.com/pricing (checked 2026-11-05) |
| Hosting or inference per sale | cust_cost | none | [FILL] | Measured |
| Off-season retention spend | R_off | $0 | [FILL] | Assumption. Lever is a January email to last season's buyers |

### Seasonal loop (season y = 1 to 3, month mo = 1 to 12)

```
buyers_y       = N_y + r * buyers_(y-1)                     # buyers_0 = 0
licenses_y     = N_cpa_y + r_cpa * licenses_(y-1)           # section 6, else 0
sales_y,mo     = buyers_y * s_mo                            # shift by L months if needed
lic_y,mo       = licenses_y * s_cpa_mo
gross_y,mo     = sales_y,mo * (P1 + u*(P_up - P1)) * (1 + b)
               + lic_y,mo * P_cpa + extra_clients_y,mo * P_client
charges_y,mo   = sales_y,mo * (1 + b) + lic_y,mo
fees_y,mo      = gross_y,mo * f_pct + charges_y,mo * f_fixed
refunds_y,mo   = gross_y,mo * q                             # Stripe keeps fees on refunded sales
disputes_y,mo  = charges_y,mo * k * (avg_sale + D_fee)
net_y,mo       = gross_y,mo - fees_y,mo - refunds_y,mo - disputes_y,mo - sales_y,mo * cust_cost - F - R_off
cash_y,mo      = cash_(previous month) + net_y,mo
```

### Seasonal outputs

| Output | Formula | Niche result |
|---|---|---|
| Buyer ceiling | B_max = N / (1 - r). At r = 0.5 it is 2N | [FILL] |
| Annual revenue at ceiling | B_max x P1 x (1 + b) + L_max x P_cpa | [FILL] |
| MRR-equivalent | Annual revenue / 12. For comparison with $1k and $10k only, not recurring | [FILL] |
| New buyers a season for $10k MRR-equivalent | 120,000 / (P1 net of fees) x (1 - r). At $49 on Stripe: 2,538 sales a year, 1,269 new at r 0.5, 1,650 at 0.35, 888 at 0.65 | [FILL] |
| Peak month share | max s_m. 32.3% in April for consumers. Size support and hosting for it | [FILL] |
| Cash low point | Lowest cash_y,mo, usually December | [FILL] |
| Off-season reserve | 8 x (F + R_off + fixed hosting). 96% of self-prepared filings are done by April 30 | [FILL] |
| Quiet-month dispute ratio | disputes / charges for May to December, against 0.75%. One dispute on a few dozen charges breaks it | [FILL] |
| Launch date vs window | Ship date against the window opening | [FILL] |

Worked check (illustrative, derived): $49, 300 new buyers a season, r 0.5, 5 CPA licenses a season at $499, r_cpa 0.65,
F $200. Ceiling 600 buyers and 14.3 licenses, $36,529 a year, about $3,044 MRR-equivalent. That fails screen T1.

### Seasonal screens

| # | Screen | Pass if | Result |
|---|---|---|---|
| T1 | Ceiling revenue | B_max x P1 + L_max x P_cpa >= $120k a year on organic channels, or a paid channel passes S2 with payback measured against one season's gross profit | [FILL] |
| T2 | Cash | Positive through the December low point with the off-season reserve held | [FILL] |
| T3 | Calendar | Launch before the window: before January 1 for consumer tax tools, before about November 30 for firm-level software (Drake discount deadline, https://www.drakesoftware.com/pricing/, checked 2026-11-05) | [FILL] |
| T4 | Pessimistic repeat | Net positive at r = 0.35 | [FILL] |
| T5 | Free substitute | Every free tool doing the core job is named, with what the paid product does that they do not | [FILL: tools and the difference] |

## 6. Multi-client tier (CPA, bookkeeper or agency license)

| Input | Symbol | Default | Niche value | Basis of default |
|---|---|---|---|---|
| License price per season | P_cpa | $499 for 10 clients | [FILL] | DTax CPA tier, the only published one (https://getdtax.com/pricing, checked 2026-11-05) |
| Extra client over the license | P_client | $49.90 | [FILL] | Derived from $499 / 10. DTax itself says "contact us" |
| Extra clients per license | extra_clients | 0 | [FILL] | No evidence |
| New licenses per season | N_cpa | none | [FILL: count of firms reached] | Measured |
| License renewal rate | r_cpa | 0.65 | [FILL] | ChartMogul top-quartile GRR 60% to 70% under $50/mo. $499 a year is about $42 a month (checked 2026-11-04) |
| Monthly license curve | s_cpa_m | Jan 0.049, Feb 0.221, Mar 0.297, Apr 0.277, May to Sep 0.010 each, Oct 0.096, Nov 0.005, Dec 0.005 | [FILL] | IRS 2025 tax-pro e-files, derived. May to Dec split assumed. When firms buy add-ons is unverified, and core tax software sells Nov to Jan |

License ceiling L_max = N_cpa / (1 - r_cpa), about 2.9 x N_cpa at 0.65. Report the CPA share of revenue. The DTax tier
costs the same per client as its consumer plan, so price a pro tier on workflow (multi-client management, white-label
reports), not on volume. CoinLedger and ZenLedger give pros free access and let clients pay, which is a channel, not a
revenue line. In subscription mode, model the tier as its own price band in section 1 with its own churn.

## 7. Verdict lines

- Ceiling against targets: [FILL: MRR or MRR-equivalent ceiling vs $1k and $10k]
- Months to $1k / $10k: [FILL]
- Cash needed and break-even month: [FILL]
- Exit range with assumptions: [FILL]
- Screens failed: [FILL]
- Weakest input (the one the verdict moves most on): [FILL]
- Base rate: about 5 to 15% of products in self-selected datasets pass $10k MRR, and the true share is lower.
