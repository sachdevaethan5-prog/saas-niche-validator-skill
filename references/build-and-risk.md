# Build and risk: what a niche costs to build and run, and what to flag

Use this to fill the build estimate, the running-cost lines and the risk flags of a niche verdict, and to decide
whether to build, build lean, buy or skip. Hours are estimates. Prices are list prices on the date shown.

Recheck after: facts here go stale (most checked 2026-11-04 or 2026-11-05). Recheck anything older than 6 months before relying on it in a verdict.

## 1. Stack options and monthly cost

| Stack | Cost at 0 customers | Gotcha | Source |
|---|---|---|---|
| Next.js + Supabase Pro + Vercel Pro + Resend | about $46/mo (Vercel $20 + Supabase $25 + domain about $1 (U)) | Vercel Hobby is "for personal, non-commercial use". Supabase Free pauses after 1 week idle | https://vercel.com/pricing, https://supabase.com/pricing (checked 2026-11-04) |
| Cloudflare Workers + D1 | $5/mo: 10M requests, 30M CPU ms, D1 25B rows read. Free tier 100k requests a day | Cheapest real option for a small paid app | https://developers.cloudflare.com/workers/platform/pricing/ (checked 2026-11-04) |
| Static site, browser-side (Cloudflare Pages) | $0 plus domain about $12/yr | Only for tools that store nothing (section 7) | research/niches/w2-tips-overtime/competitors.md (checked 2026-11-05) |
| Fly.io | 256 MB machine $2.19/mo, 1 GB $6.70. Managed Postgres from $38 | No free tier. Postgres is the expensive part | https://docs.fly.io/about/pricing (checked 2026-11-04) |
| Railway | Hobby $5 with $5 usage. Pro $20 per workspace | Past $5 you pay all usage (RAM about $10/GB-month) | https://railway.com/pricing (checked 2026-11-04) |
| Render | 750 free instance hours | Free Postgres expires after 30 days, deleted after a 14-day grace | https://render.com/docs/free (checked 2026-11-04) |
| Hetzner Cloud | from EUR 5.99/mo (excl. VAT) | Prices rose 2026-04-01 and 2026-06-15, some x86 plans more than doubled (U) | https://www.hetzner.com/cloud (checked 2026-11-04) |
| Home machine + Cloudflare Tunnel | $0 cash | Home power and internet are the uptime. Tunnel being free is (U) | https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/ (checked 2026-11-04) |

Boilerplates: free ones (Laravel starter kits, Rails 8 auth generator, https://opensaas.sh/) cover most of ShipFast
($199 to $299, https://shipfa.st/). A paid one saves maybe 5 to 15 hours (estimate). Email: Resend free 3,000/mo, Pro
$20 for 50,000 (https://resend.com/pricing). Local models on an old Intel CPU are too slow for real work: a 2012 Mac
mini measured about 6 prompt tokens/s (pipeline-architecture.md, audit C1). All checked 2026-11-04.

### Worked example: $20/mo, US cards, Next.js + Supabase + Vercel + Resend (build-stack.md Round 5, checked 2026-11-04)

| Line | 0 customers | 100 ($2,000 MRR) | 1,000 ($20,000 MRR) |
|---|---|---|---|
| Hosting (Vercel + Supabase) | $45 | $45 | $45 to $160 (estimate, compute upgrades not priced) |
| Email | $0 | $0 | $20 |
| Stripe Payments + Billing | $0 | $102 | $1,020 |
| Stripe Tax if registered | $0 | $0 | up to $100 |
| Subtotal, no AI | about $46 | about $148 (7.4%) | about $1,090 to $1,300 (5.5% to 6.5%) |
| Same on Paddle | about $46 | about $196 (9.8%) | about $1,570 to $1,680 |

## 2. Payment fees

| Option | Fee | Effective on a $20 charge | Who handles sales tax | Source (checked 2026-11-04) |
|---|---|---|---|---|
| Stripe Payments + Billing | 2.9% + $0.30 + 0.7% Billing | $1.02, 5.1% | You. Stripe Tax +0.5% (no-code) or $0.50/txn (API) | https://stripe.com/pricing |
| Stripe Managed Payments (merchant of record) | +3.5% on top, plus Billing for subscriptions | about $1.72, 8.6% | Stripe, 80+ countries | https://docs.stripe.com/payments/managed-payments |
| Paddle (merchant of record) | 5% + $0.50 | $1.50, 7.5% | Paddle. Products under $10 may price differently | https://www.paddle.com/pricing |
| Lemon Squeezy | 5% + $0.50 | $1.50, 7.5% | Lemon Squeezy | https://www.lemonsqueezy.com/pricing |
| Shopify App Store billing | 0% on first $1M lifetime app revenue, 15% above. $19 registration | 0% early | Shopify | https://shopify.dev/docs/apps/launch/distribution/revenue-share |

Rules (same sources):
- International cards +1.5%, currency conversion +1% on Stripe. Managed Payments stacking with Billing is a reading of
  the docs, not a stated line.
- Managed Payments is digital only. It excludes anything with "human intervention (such as live 1-1 coaching)"
  (https://docs.stripe.com/payments/managed-payments/eligibility). Stripe can drop a product, and you then owe the tax.
- Do not start on Lemon Squeezy: users are being moved to Managed Payments (https://www.lemonsqueezy.com/blog/2026-update).
- Shopify apps must use Shopify billing. Never build your own card form (hosted checkout keeps you out of PCI, (U)).

## 3. LLM cost per customer per month, by model family

Workload: 200 calls per customer a month, 3,000 input and 800 output tokens each (0.6M in, 0.16M out). Cost =
0.6 x input price + 0.16 x output price. Arithmetic on list prices. Batch is 50% off on all three vendors.

| Family | Model | In / out per M tokens | Per customer-month | Source (checked 2026-11-04) |
|---|---|---|---|---|
| Anthropic | Claude Haiku 5.5 (prompt up to 100k) | $0.10 / $0.50 | $0.14 | https://platform.claude.com/docs/en/about-claude/pricing |
| Anthropic | Claude Sonnet 5.5 | $2 / $10 | $2.80 | same |
| Anthropic | Claude Opus 5.5 | $4 / $20 | $5.60 | same |
| Anthropic | Claude Fable 5.1 | $10 / $50 | $14.00 | same |
| OpenAI | gpt-6-luna | $0.10 / $0.50 | $0.14 | https://developers.openai.com/api/docs/pricing |
| OpenAI | gpt-5.4-nano | $0.20 / $1.25 | $0.32 | same |
| OpenAI | gpt-5.4-mini | $0.75 / $4.50 | $1.17 | same |
| OpenAI | gpt-6.1-terra | $1 / $5 | $1.40 | same |
| OpenAI | gpt-6.1-sol | $2 / $10 | $2.80 | same |
| OpenAI | gpt-6-astra | $10 / $50 | $14.00 | same |
| Google | gemini-2.5-flash-lite | $0.10 / $0.40 | $0.12 | https://aistudio.google.com/docs/pricing |
| Google | gemini-3.1-flash-lite | $0.25 / $1.50 | $0.39 | same |
| Google | gemini-3.6-flash | $0.75 / $3.75, rising to $1.50 / $7.50 on 2027-01-01 | $1.05, then $2.10 | same |

Gotchas: Claude 4.7+ tokenizers make about 30% more tokens, so multiply Claude rows by about 1.3. Haiku 5.5 prompts
over 100k tokens cost 5x. Claude cache reads cost 0.05x to 0.1x of input, and caching stacks with batch. At a $20
price, Sonnet-class is 14% of revenue, Opus-class 28%. An agent run budgeted at $0.10 rose past $1.50 on retries
(https://www.iconiq.com/growth/reports/state-of-ai-2026). Use the cheapest model that passes a niche eval, cap usage
per plan, no unlimited AI plans or lifetime deals, and show AI output as a draft when it touches money, health or law.

## 4. Build hours by product type (estimates, not sourced)

Hands-on hours with an AI coding agent to a paid-ready MVP (auth, billing, one workflow, landing page, terms, basic
tests, deploy). From research/build-stack.md Round 5 (2026-11-04). No study measures solo MVP builds end to end.

| Product type | Build hours | Calendar wait AI cannot shorten | Maintenance h/mo | Main time sinks |
|---|---|---|---|---|
| CRUD dashboard (tracker, portal) | 40 to 80 | none | 2 to 5 | Data model, permissions, import/export |
| AI wrapper (one model call per action) | 30 to 60, plus 10 to 30 for evals | none | 3 to 8 | Prompt and eval loop, cost caps |
| Browser-side file tool (CSV in, report out) | 30 to 80 (niche deep dives, 2026-11-05) | none | low | Export formats, correctness tests |
| Chrome extension + small backend | 30 to 70 | days to 3 weeks per release | 3 to 6 | Permissions, review, target-site changes |
| Slack bot | 40 to 90 | Marketplace review (length unknown) | 3 to 6 | Rate limits outside Marketplace, OAuth |
| Shopify app | 80 to 160 | review, length not published | 4 to 10 | App Bridge, Billing API, review fixes |
| Data or scraping product | 60 to 150 | API approval if any is still granted | 10 to 25 | Source changes, blocking, ToS |
| Integration product (sync 2+ SaaS APIs) | 100 to 250 | Google restricted scopes: several weeks plus yearly audit | 8 to 20 | OAuth per provider, webhooks, edge cases |

Multipliers: x1.5 unfamiliar stack, x1.3 multi-tenant teams and roles, x2 HIPAA or SOC 2 controls. Add 10 to 20
hours of interviews. Divide by the founder's weekly hours (founder profile), then add calendar wait. At 10 to 15 h a
week, 40 to 80 h is 3 to 8 weeks and an integration product 7 to 25 weeks (audit C11). "2 to 4 weeks" cards were wrong.

## 5. AI coding speed: the evidence both ways

| Study | Result | Caveat | Source |
|---|---|---|---|
| METR RCT, early 2025, 16 experienced devs, own mature repos | 19% slower with AI. Devs expected 24% faster and believed afterwards they were 20% faster | Small, self-selected, older tools | https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ (checked 2026-11-04) |
| METR rerun, late 2025, 57 devs, 800+ tasks | Returning devs 18% faster (CI 38% faster to 9% slower). New devs 4% faster | METR calls it "an unreliable signal". Devs refused to work without AI | https://metr.org/blog/2026-02-24-uplift-update/ (checked 2026-11-04) |
| GitHub Copilot RCT | 55.8% faster on one greenfield HTTP server task | One small, well-specified task | https://arxiv.org/abs/2302.06590 (checked 2026-11-04) |
| Google enterprise RCT, 96 engineers | About 21% less time | Wide CI, internal tools | https://arxiv.org/abs/2410.12944 (checked 2026-11-04) |
| DORA 2025 survey, about 5,000 people | AI linked to higher throughput and lower stability. About 30% have little or no trust in AI code | Survey, Google-published | https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report (checked 2026-11-04) |

Planning rules: use 1.3x to 2x speedup on greenfield coding hours, nothing controlled supports 5x to 10x (estimate).
Self-reports are not evidence (METR's devs felt faster while measuring slower). AI does not shorten app review, OAuth
verification, API approval, interviews or third-party API debugging. Budget test time in every estimate (DORA).

## 6. Risk flags

Rate each none, low, medium or high, with one line and a source.

### Platform dependency and data access

| Platform | Rule | Effect | Source |
|---|---|---|---|
| Reddit | Approval required since late 2025. No new public API approvals from 2026-10-31. 2023 price $0.24 per 1,000 calls (U) | Any Reddit-data product can be cut off. Drop any "approval in about 7 days" assumption | audit-wave1.md C9, research/data-sources.md:67 (checked 2026-11-05) |
| X API | Pay per use: $0.005 per post read, $0.015 per post created. 1M reads a month = $5,000 | Read-heavy X products are not viable solo | https://docs.x.com/x-api/getting-started/pricing (checked 2026-11-04) |
| Slack | Since 2025-05-29, non-Marketplace commercial apps get 1 request a minute on conversations.history | A channel-reading bot must get into the Marketplace | https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps (checked 2026-11-04) |
| Google Gmail/Drive restricted scopes | Verification plus a third-party security assessment at least every 12 months, "several weeks" | Yearly audit bill. Cost quotes range $500 to $75k across biased sources (U) | https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification (checked 2026-11-04) |
| Chrome Web Store | Review "within a few days, but it can take up to a few weeks" | Plan 1 to 3 weeks, ask narrow permissions | https://developer.chrome.com/docs/webstore/review-process (checked 2026-11-04) |
| Shopify | Shopify billing only, session tokens, latest App Bridge. Review length not published | Stripe is out, review is calendar risk | https://shopify.dev/docs/apps/launch/shopify-app-store/app-store-requirements (checked 2026-11-04) |
| Exchange or POS APIs | Example: Kalshi's Developer Agreement limits API use to "a members own trading" and bars sharing API data with third parties. Lightspeed bars third-party processors for new shops since 2023 | Read every platform's developer terms before planning "connect your account". CSV upload by the user is the usual safe route | research/kalshi-platform-facts.md, research/niches/bike-shop-service-desk/competitors.md (checked 2026-11-05) |

Also flag demand that comes from one aggregator only (app store, search, marketplace), which can commoditize you.

### Regulated data

| Trigger | Cost or duty | Source |
|---|---|---|
| HIPAA (any PHI) | Supabase HIPAA only on Team ($599/mo) plus add-on. Vercel BAA $350/mo on Pro. About $950+/mo before customer one | https://supabase.com/pricing.md, https://vercel.com/pricing (checked 2026-11-04) |
| SOC 2 asked by a buyer | Type 1 audit $5k to $30k, all-in year 1 $15k to $60k+ (compliance vendors, biased up, (U)) | https://drata.com/learn/soc-2/cost (checked 2026-11-04) |
| COPPA | Applies to services directed to children under 13. Avoid kid-facing niches | https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions (checked 2026-11-04) |
| GDPR (EU users) | Privacy policy, vendor DPAs, deletion on request (U, not read) | https://eur-lex.europa.eu/eli/reg/2016/679/oj |
| NJ breach law | Covers SSN, license, card numbers, and username or email plus password. Notify the State Police before customers. A vendor must tell its business client "immediately". Encrypted data is outside it | https://pub.njleg.gov/bills/2018/PL19/95_.HTM, https://pub.njleg.gov/bills/2004/PL05/226_.HTM (checked 2026-11-05) |
| AI accuracy | Moffatt v. Air Canada (2024-02-14): the company owns what its chatbot tells customers ($650.88 damages) (U) | https://www.mccarthy.ca/en/insights/blogs/techlex/moffatt-v-air-canada-misrepresentation-ai-chatbot |

Use a hosted login provider so you store no passwords. That alone keeps most small tools out of breach-notice law.
### Texting rules

Autodialed texts to cell numbers need prior express consent, marketing texts prior express written consent
(47 CFR 64.1200(a)(1), (a)(2), https://www.ecfr.gov/, checked 2026-11-05, texts as calls is (U)). Status texts after
the customer gives a number are informational. Collect a consent checkbox at intake and honor STOP. Twilio US:
$0.0083 per segment plus $0.0035 to $0.005 carrier fees plus 10DLC registration (amount not shown)
(https://www.twilio.com/en-us/sms/pricing/us, checked 2026-11-05). About $6 per 500 texts (estimate).

### Tax data: Safeguards Rule and IRC 7216

| Rule | What it requires | Source (checked 2026-11-05) |
|---|---|---|
| FTC Safeguards Rule, 16 CFR 314 | Tax preparers are financial institutions. A vendor with access is a "service provider" the firm must bind "by contract". Elements: written program, MFA "for any individual accessing any information system", encryption in transit and at rest, logging, annual pentest, scans every 6 months, incident plan. Firms under 5,000 consumers are excused from the risk assessment, pentest, incident plan and board report, not from MFA, encryption or the written program. FTC notice within 30 days for breaches of 500+ | https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314 |
| IRS Pub 4557, Pub 5708 | A written information security plan is required "regardless of size". Pub 5708 is a free WISP template that holds vendors to the firm's WISP | https://www.irs.gov/pub/irs-pdf/p4557.pdf, https://www.irs.gov/pub/irs-pdf/p5708.pdf |
| IRC 7216, 6713 | Anyone providing services in connection with return preparation, including "a person who develops software that is used to prepare or file a tax return", may not use or disclose the data for anything else without written, voluntary consent. Consent cannot be a condition of service. No solicitation lists. Disclosure outside the US needs consent. Misdemeanor up to $1,000 and 1 year. Civil $250 per use, up to $10,000 a year | https://www.govinfo.gov/link/uscode/26/7216, https://www.ecfr.gov/current/title-26/section-301.7216-1 |
| Preparer status, IRC 7701(a)(36), 6694 | Output that makes the return "largely a mechanical or clerical matter" counts as preparation. Penalty greater of $1,000 or 50% of income per return. Safer shape: show totals under each candidate treatment and leave the choice to the user | https://www.ecfr.gov/ (301.7701-15), https://www.govinfo.gov/link/uscode/26/6694 |

Year-1 cash for a vendor that stores client tax documents: about $5,800 to $10,000 (pentest $3,500 to $5,999,
scans free to $699/yr, cyber plus E&O insurance), or $21,000 to $70,000 if a buyer demands SOC 2. At a $149 season
pass that is 40 to 70 passes before profit. A tax-report tool that stores nothing: about $500 to $3,800 (lawyer
review, optional E&O). Pentest prices: https://www.intruder.io/pricing, https://www.getastra.com/pricing.

Unsettled: upload-only links vs the MFA rule, US-hosted LLM calls as a 7216 "disclosure", client names plus status as
return information. No 6694 or 7216 case against a crypto tax tool was found (absence of evidence only).

### E&O and cyber insurance (insurer and broker pages, biased)

| Source | Product | Price | Source (checked 2026-11-05) |
|---|---|---|---|
| The Hartford | Tech E&O | $146/mo average minimum | https://www.thehartford.com/professional-liability-insurance/cost |
| Insureon | Tech E&O, SaaS, $1M limit, $2,500 deductible | $126/mo, $1,516/yr | https://insureon.com/technology-business-insurance/saas-companies/cost |
| Insureon | Cyber, IT companies | $130/mo, $1,556/yr | same |
| NEXT Insurance | Professional liability, software developers | $90/mo average | https://www.nextinsurance.com/professional-liability-insurance/cost/ |
| TechInsurance | E&O median | $61/mo, $728/yr (U) | https://www.techinsurance.com/errors-omissions-insurance/cost |

Working range: E&O $730 to $1,750 a year, cyber about $1,550, both $2,300 to $3,300. Only a real quote settles it.
Insurance does not replace a terms cap: crypto tax tools say "tool, not advice" and cap liability at $100 or 3 to 6
months of fees (https://business.cointracker.io/terms, https://coinledger.io/terms-conditions, checked 2026-11-05).

### State sales tax on SaaS

- NJ TB-72: "most charges for SaaS are not subject to Sales Tax", but an "information service" is taxable
  (https://www.nj.gov/treasury/taxation/pdf/pubs/tb/tb72.pdf). Reports built only from the buyer's own data are
  "personal or individual" and not taxable. Compiled data sold to many (lead lists, market data) is taxable
  (https://nj.gov/treasury/taxation/infoservices.shtml). Both checked 2026-11-05. A downloadable app is taxable
  prewritten software for personal-use buyers (U).
- Other states: most use a $100,000 nexus threshold, Texas and Pennsylvania tax SaaS, California mostly does not (U,
  vendor blog https://www.trykintsugi.com/blog/sales-tax-nexus-by-state-in-2026). At $20/mo that is 400+ customers in
  one state. A merchant of record buys EU VAT handling for 2.5 to 3.5 points of revenue (estimate).

### Cancellation law status (as of 2026-11-05)

| Rule | Status | Source |
|---|---|---|
| FTC click-to-cancel (2024 amendments to 16 CFR 425) | Vacated by the Eighth Circuit 2025-07-08 (U). Removed from the CFR 2026-02-12. ANPRM 2026-03-13, comments closed 2026-04-13. No proposed rule found | https://www.federalregister.gov/documents/2026/02/12/2026-02866/revision-of-the-negative-option-rule-withdrawal-of-the-cars-rule-removal-of-the-non-compete-rule-to |
| ROSCA, 15 U.S.C. 8403 | In force. Disclose terms before billing info, express informed consent, "simple mechanisms" to stop charges | https://www.govinfo.gov/ |
| California ARL (AB 2863) | Applies to consumer contracts from 2025-07-01. Online cancel "immediately" via a prominent link, consent records 3 years, fee change notice 7 to 30 days, annual reminder for annual plans. Read on a mirror (official site 403) | https://calmatters.digitaldemocracy.org/bills/ca_202320240ab2863 |
| New Jersey | No general auto-renewal law. S2062 pending, not enacted as far as found | https://pub.njleg.gov/Bills/2026/S2500/2062_I1.HTM |

A one-time purchase per season avoids ROSCA and auto-renewal rules, at the cost of renewal revenue. B2B is likely outside California's law (U).

### Other flags

Human-delivered services cannot use Managed Payments. Some universities claim student software built with university
resources or in a class, lab, grant or campus job (check if the founder profile says student). Scrapers and
integrations break: budget 8 to 25 maintenance hours a month.

## 7. Browser-side pattern that avoids storing sensitive data

Shape: a static page parses the user's own CSV or XLSX export in the browser, computes, and exports a CSV or PDF.
Nothing is uploaded or stored server-side. Sell by license key or one-time checkout on hosted payments.

Why it works: no stored client data means no breach-notice duty, no WISP or pentest for the vendor and no SOC 2 ask.
Reports from the buyer's own data are not an NJ information service. A user's own CSV upload avoids API terms that
bar third-party collection (Kalshi). Launch cost is under $100: domain about $12, Cloudflare Pages free, card fees
only on sales (research/niches/w2-tips-overtime/competitors.md, checked 2026-11-05). Proposed so far for the W-2
overtime tie-out, a local-only return-status board, a TaxDome switch calculator and a Lightspeed-to-Shopify history
import (research/niches/*/competitors.md).

Limits: correctness liability stays, so test on real exports only. No server data means no sync and a weak retention
hook, which suits one-time or seasonal pricing. It is easy to copy, and a $20 chat plan with code execution can often
do the same math (kalshi-platform-facts.md). Whether IRC 7216 reaches a browser-only tax or W-2 helper is not settled.
Keep any model API call in the US, or get consent, if the file holds tax data.

## 8. AI era: what to avoid and what gained

From research/ai-era.md (checked 2026-11-04).

| Avoid | Evidence |
|---|---|
| Thin wrappers selling one model capability (writing, summaries, PDF chat, slides) | Jasper -16%, Writesonic -17% traffic, Jan 2026 (https://www.searchenginejournal.com/google-gemini-gains-share-as-chatgpt-declines-in-similarweb-data/564690/). Copy.ai folded into Fullcast 2025-10-15 |
| Consumer answer or homework content | Chegg revenue -30%, subscribers -31%, Q1 2025 (https://www.edtechinnovationhub.com/news/chegg-q1-2025-revenue-down-30-as-company-restructures-and-explores-strategic-alternatives) |
| Horizontal internal tools buyers now build (workflow automation, admin panels, dashboards, forms, basic CRM) | 35% of Retool users replaced one SaaS tool, 78% plan more, biased sample (https://retool.com/blog/ai-build-vs-buy-report-2026) |
| Generic AI receptionists and voice agents for SMBs | Crowded, per-minute prices falling (crowding counts U) |
| Copilots in fields model labs target (legal drafting, marketing content, data analysis) | Cowork plugin sell-off 2026-02-03 (https://finance.yahoo.com/news/anthropics-ai-tools-deepen-selloff-054551832.html) |
| Flat-rate unlimited AI plans | Bessemer "Supernovas" about 25% gross margin (https://www.bvp.com/atlas/the-state-of-ai-2025) |
| Products whose only edge is UI or code | Photoshop and Figma UI clones in weeks (https://www.shokunin.studio/blog/2026/10/9/attack-of-the-vibe-coded-photoshop-clones) |
| Tools a $20 chat plan plus the user's own export replaces | Bank statement converter new subscribers 191 to 45 a month in 2026, self-reported (https://bankstatementconverter.com/blog/posts/2026-08-28-business-is-dying/) |

| Gained | Evidence |
|---|---|
| Vertical systems of record in messy, regulated or multi-party workflows | Thomson Reuters Legal +9% organic Q3 2026 (https://www.sec.gov/Archives/edgar/data/0001075124/000119312526444408/d65855dex991.htm) |
| Service as software: sell the finished outcome in outsourced, labor-short, standardized work | About $6 of services spend per $1 of software (https://sequoiacap.com/article/services-the-new-software/, 2026-03-05). Margins unproven at small scale |
| Outcome or usage pricing where the outcome is countable | Outcome-based rose 18% to 23% of AI builders in six months (https://www.iconiq.com/growth/reports/state-of-ai-2026). "From 2%" is (U), audit C14 |
| Back-office automation for one industry, industry document processing with verifiable output, licensed or accumulated data | Labor shortage and outsourced spend (Sequoia, above) |
| Guardrails for vibe-coded apps | Least verified item |

## 9. Moats a small founder can build

| Moat | Read | Evidence |
|---|---|---|
| System of record in a niche | Strongest option. Pick records that are messy, regulated or shared with outside parties | Incumbent revenue held in the 2026 sell-off (ai-era.md Round 2) |
| Proprietary data | Real but slow. Build it as a by-product of the system of record | Harvey and LexisNexis license deal (U) |
| Workflow plus integrations | Useful, not enough alone | Klarna unified data first (https://www.diginomica.com/those-shutting-down-salesforce-and-workday-rumors-klarna-no-we-didnt-replace-saas-llm-admits-ceo) |
| Compliance and licensing | Good filter: regulated buyers cannot use a weekend clone. Also cuts against a new solo vendor | Buyers chose a $5k known vendor over a startup that "didn't feel ready" (candidates-round1.md) |
| Distribution in the niche | Necessary, not a moat alone. Attention is the scarce input | r/SaaS user voice, permit-service teardown (U) |
| Community | No evidence found | none |

Defensibility score, 0 to 2 each, below 6 of 12 means a feature, not a business (ai-era.md):
1. System of record for something the customer cannot lose. 2. A customer's own vibe-coded build would be risky.
3. Needs data a general model cannot get. 4. Outcome countable and priced against labor. 5. Frontier labs and big
horizontal agents clearly do not care. 6. The founder has a channel that does not depend on "AI" as the pitch.

## 10. Buy instead of build

Multiples (audit C7, use these, not the older 4.3x): Acquire.com Jan 2026 report, median 3.9x profit in 2024 and
2025, 81 days on market (https://blog.acquire.com/acquire-com-biannual-acquisition-multiples-report-jan-2026/,
marketplace self-report, checked 2026-11-04). Plan SDE x 3.0 low, 3.9 base, 5.0 to 7.0 high (FE International, clean
businesses under $2M aged 3+ years). Churn over 5% a month: low case. Under 2 years old: base at most
(research/saas-finance.md). Revenue view (U): median ask about 2.0x trailing revenue on 651 listings, BizBuySell
software 1.51x. Plan 1.5x to 3x annual revenue if steady or rising, lower if falling. Public indexes (SaaS Capital
5.0x run-rate, Dealroom 2.1x EV/NTM) use other company sets, so name the index (audit C18).

Marketplace fees (checked 2026-11-04):

| Marketplace | Seller fee | Source |
|---|---|---|
| Acquire.com | Under $250k ask: 8% closing fee plus $25/mo listing | https://acquire.com/seller-pricing/ |
| TrustMRR | Listing $0, for-sale $29 / $199 / $499, 3% fee plus half of Escrow.com. Lump sum only, no earnouts. Verified revenue can differ up to 30% from the provider dashboard | https://www.trustmrr.com/faq |
| Flippa | From $29 for 60 days plus 10% success fee. Brokered $399 to $1,299 plus 8% to 10% | https://flippa.com/pricing |
| Microns | No listing fee, optional transfer 8% to 10% (U) | https://www.microns.io/transfer-service |

Diligence checklist: (1) revenue verified at the payment provider, 12+ months by month, churn, refunds, chargebacks.
(2) Customer concentration (none over 20%) and lifetime-deal or prepaid obligations. (3) Signup sources, since a
founder's personal audience does not transfer. (4) Every API and marketplace it depends on, and whether access
transfers. (5) Real bills with invoices. (6) Run the code locally, check secrets and licenses. (7) How subscriptions
move to the buyer's payment account (cards may need re-entry, (U)). (8) Asset purchase agreement, IP, domain and
trademark transfer, short transition support. (9) Whether the seller collected sales tax or VAT (U).

Worked warning: SaasNiche on TrustMRR asks $20,000 on $210 MRR, a 7.9x run-rate multiple, with verified revenue
falling from $923 (May 2026) to $229 (Oct 2026), lifetime-deal buyers owed service, and a Reddit data dependency
(https://trustmrr.com/startup/saasniche.md, checked 2026-11-05, audit C3). An older "$45k ask, $3.4k 30-day" snippet
is wrong. Rule: an ask over 3x to 5x the planning range on falling revenue is a rebuild or skip.
