# Demand evidence: where it comes from and how to collect it

Use this to pick which sources to pull for a niche, how to pull each one without breaking terms, and how to turn
raw posts and reviews into scored pain points that cannot be hallucinated.

Recheck after: facts in this file go stale. Recheck anything older than 6 months before relying on it in a verdict.
Reddit dates and policies change fastest (several moved in 2026).

Marks: (U) = seen only at a secondary source. (vendor) = a company selling the fix. "Plain server" = a read-only GET
from a home server with an honest non-browser User-Agent, no bot-check bypass. All tests below were run that way.

## Rules that decide most cases

1. Never scrape Reddit directly, never drive a person's browser with an agent to collect pages, never bypass a
   bot check. Sites that return 403 or a challenge are read by a human or skipped.
2. Verbatim quotes go into the evidence store only from sources whose terms allow storage (Apple RSS, WordPress.org,
   HN, Stack Exchange, GitHub, the founder's own interview notes). G2, Capterra, GetApp and Software Advice give
   counts with links only, in the reader's own words.
3. Every pain point keeps: verbatim quote, permalink, author, post date, score, fetch date. Code checks the quote is
   an exact substring of the stored raw text. A model never adds a quote.
4. Scores come from counts anyone can check (distinct authors, sources, months, paid-tool mentions). Never from model
   confidence.
5. Low-star reviews of paid apps beat forum complaints: the reviewer already pays.

## Source table

Signal key: P = pain, F = frequency, W = willingness to pay, C = competition, M = market size or proof.

| Source | Signal | Exact endpoint or method | Cost | Limits | Terms risk | Plain server | Checked |
|---|---|---|---|---|---|---|---|
| Reddit official Data API | P F | OAuth API. New requests closed 2026-10-31 | Free tier for approved non-commercial apps. Commercial by contract only | 100 queries/min per OAuth client, averaged over 10 min. Unauthenticated traffic blocked | Not available to a new user | No | 2026-11-04 |
| Reddit .json, old.reddit, RSS, HTML | P F | none | n/a | www 403 "blocked due to a network policy", old.reddit 302 to login, RSS 403 then 429 | High. User Agreement bans scraping, robots.txt `Disallow: /` | No | 2026-11-04 |
| Arctic Shift API | P F, upvotes | `GET arctic-shift.photon-reddit.com/api/posts/search`, `/api/comments/search`, `/api/subreddits/search`, `/api/posts/search/aggregate` | Free | Dynamic. 429 with `X-RateLimit-Reset` (seconds). Big subreddits time out without a date window | Against Reddit's written policy (see Reddit section) | Yes | 2026-11-05 |
| Arctic Shift dumps | P F, full history | Monthly .zst pairs (RC comments, RS posts), links at github.com/ArthurHeitmann/arctic_shift/blob/master/download_links.md | Free (disk) | 74 GB a month, whole site, not split by subreddit | Same as API | Yes | 2026-11-05 |
| HN Algolia | P W C | `hn.algolia.com/api/v1/search` and `/search_by_date`, `tags=comment` or `ask_hn`, `numericFilters=created_at_i>EPOCH` | Free | About 10,000/hour per IP (U) | Low | Yes | 2026-11-04 |
| HN Firebase | full threads | `hacker-news.firebaseio.com/v0/` | Free | "currently no rate limit" (github.com/HackerNews/API) | Low, MIT | Yes | 2026-11-04 |
| Apple review RSS | P F (1 and 2 star) | `itunes.apple.com/us/rss/customerreviews/page=N/id=ID/sortby=mostrecent/json` | Free | 10 pages x 50 = 500 newest per country | Low to medium. Undocumented. robots.txt disallows `/*/rss/*` for crawlers | Yes | 2026-11-05 |
| Apple Search and Lookup | C M (rating counts, last update) | `itunes.apple.com/search?term=&entity=software`, `/lookup?id=` | Free | About 20 calls/min (performance-partners.apple.com/search-api) | Low. Promotional-use terms | Yes | 2026-11-04 |
| Google Play | C M | Detail page `play.google.com/store/apps/details?id=` for rating and count only | Free | n/a | Review text: robots.txt disallows `/_` and `/store/getreviews`, Google Terms (2026-07-30) ban automated access against machine-readable instructions. Review text is manual only | Ratings yes, reviews no | 2026-11-05 |
| Chrome Web Store | C M (users, ratings) | Detail page HTML | Free | n/a | robots.txt disallows `/detail/*/reviews`. Counts only | Yes, counts | 2026-11-04 |
| Shopify App Store | P W (merchants who pay) | `apps.shopify.com/{app}/reviews?ratings[]=1&ratings[]=2` | Free | Keep volume low | Medium. robots.txt allows review pages, blocks `*q=*`. Shopify ToS (2026-10-20) bans robots, unclear if it binds a visitor with no account | Yes | 2026-11-04 |
| Shopify Community | P | `community.shopify.com/latest.json` (Discourse) | Free | n/a | robots disallows `/search` and `.rss`, allows topic JSON. Terms not read | Yes | 2026-11-05 |
| WordPress.org plugins | P C M (installs, rating split) | `api.wordpress.org/plugins/info/1.2/?action=query_plugins&request[search]=`, reviews feed `/support/plugin/{slug}/reviews/feed/` | Free | none stated | Low | Yes | 2026-11-04 |
| Xero App Store | P W | `apps.xero.com/us/app/{slug}/reviews` (text on page) | Free | n/a | Medium-low at low volume. No scraping clause, sec. 14 bans copying (xero.com/us/legal/terms, 2026-10-26) | Yes | 2026-11-05 |
| Intuit Accountants Community | P (tax pros) | `accountants.intuit.com/community/` threads via sitemap | Free | n/a | Low. robots allows threads, disallows `/rss/`, search, members. Forum terms: no scraping clause | Yes | 2026-11-05 |
| Stack Exchange | P F (how-to) | `api.stackexchange.com/2.3/search/advanced?q=&site=` | Free | 300/day no key, 10,000/day with key, ban above 30 req/s | Low to medium. Dumps need login and ban LLM training (U) | Yes | 2026-11-04 |
| GitHub issues | P W (requests with reactions) | `api.github.com/search/issues?q="would pay" is:issue&sort=reactions` | Free | 10/min unauth, 30/min with token, 1,000 results per query | Low | Yes | 2026-11-04 |
| Product Hunt | C, launch comments | GraphQL `api.producthunt.com/v2/api/graphql`, developer token | Free | 6,250 complexity points and 450 requests per 15 min | Medium. Non-commercial by default (producthunt.com/v2/docs) | Untested, needs account | 2026-11-04 |
| X | P, real time | X API pay-per-use | $0.005 per post read, $20 promo credit after first purchase | 3 million reads/month (docs.x.com pricing). Blogs saying 2 million are wrong | Low with the API | Untested, needs account and card | 2026-11-04 |
| YouTube comments | P | Data API v3 `commentThreads.list` | Free | 10,000 units/day, 1 unit per call, `search.list` 100/day | Medium. 30-day storage cap, aggregate only within one content owner | Untested, needs key | 2026-11-04 |
| Google Trends | trend direction | Official API alpha by application. pytrends archived 2024 | Free | n/a | Medium for unofficial routes | No | 2026-11-04 |
| Keyword Planner | M W (volume, CPC) | Google Ads account | Free | Ranges without ad spend (U, vendor blogs only) | Low | Needs account | 2026-11-04 |
| DataForSEO | M W, SERP | REST API | $50 minimum top-up, never expires. Volume $0.06 per task of up to 1,000 keywords (queue, 1 to 3 h), $0.09 live. SERP from $0.0006 | Live 12/min (U) | Low | Untested, needs account | 2026-11-04 |
| TrustMRR | M (verified revenue by category) | Public `trustmrr.com/api/ai/discovery`, `/startup/{slug}.md`. Keyed `/api/v1/startups` | Public free, key price not stated | 10/min standard, 60/min premium | Medium. AUP bans "cloning businesses" and bulk republication. Market sizing is fine, picking one startup to copy is not | Yes, public endpoint | 2026-11-04 |
| Acquire.com | M (asking price, TTM revenue) | `app.acquire.com/sitemap.xml` then `/public/` listings (1,243 on 2026-11-04). Slugs carry niche and size | Free | n/a | Medium. robots allows `/public/`. Terms not read | Yes | 2026-11-04 |
| Mastodon, Lemmy, Bluesky | P | `mastodon.social/api/v1/timelines/tag/{tag}`, `lemmy.world/api/v3/search`, `public.api.bsky.app` searchPosts | Free | Lemmy crawl-delay 60. Bluesky 403, needs login (U) | Low | Mastodon and Lemmy yes but near-empty for SMB niches. Bluesky no | 2026-11-05 |

## Reddit: status and dates

| Date | Event | Source (checked) |
|---|---|---|
| 2023 | Pushshift moderator-only. Still mod-only per a 2026-10 comment (U) | r/redditdev 1x1wnld (2026-11-04) |
| 2025-11-12 | Responsible Builder Policy announced: no API access without approval | news.ycombinator.com/item?id=45907209 (2026-11-04) |
| 2025-11-30 | GummySearch stops signups. Reddit refused it a commercial license. Data deleted 2026-12-01 | gummysearch.com/final-chapter (2026-11-04) |
| 2026-05-28 | Unauthenticated .json shut off (U, vendor source). The block itself is confirmed | dev.to/tonywangca/why-reddit-blocked-unauthenticated-json-in-2026-and-how-to-still-get-reddit-data-58b9 (2026-11-05) |
| 2026-10-31 | "New requests for public API access will no longer be accepted" | reddit.com/r/redditdev/comments/1wubcvf (read via Arctic Shift, 2026-11-05) |
| 2026-11-13 | RSS retired. "there is no replacement" outside communities you moderate. Old Reddit login-only, limited to users active in the last 6 months | reddit.com/r/modnews/comments/1wubgvt (2026-11-05) |
| 2026-11-30 | Migration bounty registration closes | 1wubcvf (2026-11-05) |
| 2027-01-12 | Access starts closing for unregistered apps | 1wubcvf (2026-11-05) |
| March 2027 | "Public access will close for all remaining apps and users" | 1wubcvf (2026-11-05) |

The old "self-service closed November 2025, approval in about 7 days" claim is stale. Since 2026-10-31 there are no
new approvals (audit-wave1.md C9). The "10 queries/min without OAuth" claim is wrong: the Data API Wiki says
unauthenticated traffic is blocked, and live tests confirmed it.

**Policy on third-party archives (Arctic Shift, Pushshift dumps).** Read at the source on 2026-11-05:
- Developer Platform FAQ ("Updated May 28, 2026", web.archive.org/web/20261001214401/https://support.reddithelp.com/hc/en-us/articles/14945211791892):
  RFR is "the only official and authorized avenue" for research. Using "unauthorized third-party tools" is a violation.
- Responsible Builder Policy ("Updated June 05, 2026", web.archive.org/web/20260828024612/https://support.reddithelp.com/hc/en-us/articles/42728983564564):
  research with data "collected outside of the RFR Program is in violation". Bans commercial and non-commercial
  "mining, scraping". Apps "including bots, AI agents" must register.
- Data API Terms (Rev. 2026-07-20, redditinc.com/policies/data-api-terms): cover materials "whether using the Data APIs
  or not". 2.4 bans ML training without rightsholder permission. On loss of access, delete stored content and
  "models that were derived from User Content".
- Developer Terms (Rev. 2026-03-24) 4.1 and the FAQ define commercial as any use "by or on behalf of a business",
  including free features available for upsell. Choosing a business to start sits near that line (a reading, not a ruling).
- Public Content Policy (2026-10-06): non-commercial "learning and community" use is allowed. "talk to us" for commercial.
- Reddit for Researchers: needs an accredited university, institutional email, IRB proof, a sponsor, non-commercial
  purpose, max 1 year, delete data after. A business-selection project does not qualify.
- Arctic Shift's maintainer (issue #91, 2026-11-01): "do whatever you want with it. Just adhere to the rate limits".
  That is Arctic Shift's permission, not Reddit's.
- Enforcement found so far targets companies (Reddit v. SerpApi, Oxylabs, AWMProxy, Perplexity, filed 2025-10-22,
  SerpApi motion to dismiss largely denied 2026-07-31 (U)). No case against an individual doing private research found.

**Reddit options for a personal workflow** (user-voice-access.md, checked 2026-11-05):

| Option | Gives | Rule status |
|---|---|---|
| A. No Reddit after March 2027 | nothing new | Clean |
| B. A human reads target subreddits in a logged-in browser and logs permalinks plus own notes | best threads, about 15 min a week | Ordinary use. Business purpose near the commercial line. Default |
| C. One-time Arctic Shift pull of small niche subreddits, stored locally, never resold | full history offline | Against Reddit's written policy. Needs the user's explicit OK |
| D. Ongoing Arctic Shift API | live data | Same as C and likely to break |
| E. SERP API with `site:reddit.com` | snippets and URLs | The route Reddit is suing over. Avoid |

If a product is ever sold, no Reddit text can be inside it either way.

## Arctic Shift usage tips (if option C or D is approved)

- Text search needs `subreddit` or `author` (`title`, `selftext`, `query` for posts, `body` for comments). Always pass `after=` and `before=` (a month or less for big subreddits) and walk the window.
  `/api/posts/search?subreddit=SaaS&query="would pay"` returned 422 "Timeout" in under 1 s. Same with
  `&after=2026-08-01` returned 200 in 6.8 s. `subreddit=AskReddit&body=spreadsheet` times out,
  `subreddit=smallbusiness&body=spreadsheet` works (checked 2026-11-04).
- Phrase match is loose (Postgres full text). Code must recheck the exact phrase.
- Scores read 0 or 1 until about 36 hours after posting. Refetch after 2 days before scoring.
- On 429, wait `x-ratelimit-reset` seconds (29 seen). Comment aggregates timed out for every subreddit tried.
  Instability: down about a day in October 2026, issues #84 (comments lag 1 to 2 days, 2026-10-21), #86 (2026-10-26),
  #89 (HTTP 500, 2026-10-28), github.com/ArthurHeitmann/arctic_shift/issues (checked 2026-11-04). A mod says Reddit's
  coming ID randomization will stop it (U). New 13-character comment IDs seen (U).

**Dump sizes** (academictorrents.com, checked 2026-11-05, no download): 2026-09 is 51.95 GB comments + 22.41 GB posts
= 74.4 GB. 2026-08 is 74.6 GB. 2026-01 is 61.6 GB. Full 2005-06 to 2025-12 set is 3.8 TB. The per-subreddit set (top
40k) stops at 2023-12. Latest monthly release 2026-09, published 2026-10-11.

Estimated per-subreddit size, all history, uncompressed (post and comment counts from Arctic Shift times 3.7 KB per
post and 2.7 KB per comment, checked 2026-11-05):

| Subreddit | Posts | Comments | Est. size |
|---|---|---|---|
| Kalshi | 16,514 | 111,639 | 0.36 GB |
| taxpros | 25,169 | 244,732 | 0.75 GB |
| Bookkeeping | 26,572 | 177,654 | 0.57 GB |
| bikeshop | 19,329 | 38,514 | 0.17 GB |
| CPA | 145,935 | 1,209,942 | 3.8 GB |
| shopify | 132,367 | 705,703 | 2.4 GB |
| SaaS | 261,877 | 1,609,127 | 5.3 GB |
| smallbusiness | 387,349 | 3,747,641 | 11.5 GB |
| Accounting | 493,741 | 5,454,924 | 16.4 GB |
| Entrepreneur | 766,651 | 5,319,893 | 17.1 GB |

## Sources a human must read (blocked or terms ban automation)

| Source | Plain-server result | What the terms allow | How to use |
|---|---|---|---|
| G2 | 403 | Terms (2026-07-09, legal.g2.com/terms-of-use): business use only. Sec. 3 bans copying. 9(a) bans automated collection "including ... headless browsers". 9(c) bans using content to train, test or evaluate any ML model or dataset, internal or external | Human tally only |
| Capterra, GetApp, Software Advice | 403 | One set of terms (2026-05-04, archived web.archive.org/web/20261005182556/https://www.capterra.com/legal/terms-of-use/), names G2.com, Inc. Same clauses as G2, sec. 10 bans automation and AI use | Human tally only |
| TrustRadius, Trustpilot | 403 | TrustRadius not read (U). Trustpilot robots `Disallow: /`, API sold to businesses (U) | Human only. Trustpilot is consumer-heavy |
| Upwork, Indie Hackers | 403. Upwork RSS gone since 2024 (U) | Upwork API partner-gated (U). IH robots disallows `/api/` | Human only |
| Discord servers | needs account | Terms (2025-09-29) ban scraping "without our written consent" | Human only. Highest value where a product has an official server |
| Facebook groups | login | Meta terms 3.2 ban automated collection without permission | Human only |
| Quora, TaxProTalk, Bike Forums | 403 or Cloudflare challenge | Quora robots `Disallow: /`. Others not read | Skip Quora. Others human only |
| mtbr (VerticalScope) | Plain GET 200, AI agents redirected to tollbit.mtbr.com | Terms ban collecting "by any means (automated or otherwise" and AI processing. Non-commercial license | Human only |
| BBB | 200 | "solely for your direct use", no aggregation (bbb.org/terms-of-use). Search path `/*?` disallowed | Human, low volume |
| Google Play review text | robots blocks review paths | see table above | Human only |

All checked 2026-11-04 or 2026-11-05. Sources: research/data-sources.md, research/user-voice-access.md.

**Human tally procedure for G2 and Capterra** (about 30 minutes per incumbent, once per finalist pass, not weekly):
1. The workflow gives the reader: incumbent, review page URL, filters (1 and 2 stars, last 12 months, company size
   1 to 50).
2. The reader reads up to 40 reviews and records theme, count and review URLs, in their own words. No copied
   sentences, no screenshots, no agent in the browser.
3. Store as evidence type "manual, G2" or "manual, Capterra". The quote checker skips it. The score treats it as counts
   with links.
4. A strict reading of G2 sec. 3 could cover even hand notes. Paraphrased counts are the conservative reading, not a
   legal opinion.

## Source plans by niche type

Automated = plain code, read-only, honest User-Agent, rate-limited. Manual = a human in their own browser.

| Niche type | Automated, weekly | Manual | Skip |
|---|---|---|---|
| General SMB (default discovery) | Shopify App Store low-star pages (up to 50), WordPress.org API and feeds (20 plugins), Apple RSS (up to 30 apps), HN Algolia (40 queries), Stack Exchange (40), GitHub issues (20), Play and Chrome rating counts (40 pages), Shopify Community JSON (20) | G2 and Capterra tallies for the top 3 incumbents once a niche passes the first gates. Reddit option B | Trustpilot, Quora, Bluesky, Mastodon, Lemmy, Play review text |
| Accounting and tax firms | Intuit Accountants Community (up to 50 threads from the sitemap. ProSeries board 29,669 threads, Lacerte 11,258, ProConnect 8,819). Apple RSS for client-portal apps. Xero and QuickBooks app store reviews | G2 and Capterra tallies of practice tools. TaxProTalk and tax-pro Facebook groups December to April. Reddit B on r/taxpros, r/Bookkeeping, r/CPA | |
| Consumer finance or trading apps | Apple RSS weekly (500-review cap fills in about 18 days on a big app). HN and money.SE saved searches | Official Discord help and tax channels. X reads optional ($5 per 1,000, needs account and OK). Reddit B | App reviews miss seasonal pain: 0 real tax mentions in 500 Kalshi reviews (2026-10-16 to 11-03). Poll weekly to catch the season |
| Local retail on a POS (bike, music, outdoor) | Xero App Store reviews of the POS (Lightspeed X-Series: 127 reviews, 3.9 stars, 18% 1 star), Shopify App Store, Apple RSS for the POS's companion apps, monthly | G2 or GetApp tallies of the POS. Owner conversations, which carry more signal than any web source found. Reddit B | Hobby forums (riders, not owners) |
| Platform ecosystem (Shopify, Atlassian, WordPress) | Marketplace low-star reviews of top apps in the category, platform forum feature requests | | |

Gotchas (checked 2026-11-05): reviews skew to angry switchers, so count distinct reviewers and dates and do not read
a 1-star share as market truth. A marketplace shows only users of that one integration. Vendor forums (Intuit) show
pain with that vendor only and are moderated by it (U). Lightspeed's reviews live on Xero, Shopify, Apple and GetApp.

## How idea-finder tools get data, and why they fail

| Product | Data route | Outcome | Source (checked 2026-11-04) |
|---|---|---|---|
| GummySearch | Official Reddit API, paid tier from 2023-07. Pushshift for comments until 2023-05 | License refused 2025. Closed. About $35K MRR reported (U) | gummysearch.com/releases, /final-chapter |
| PainOnSocial | Perplexity API search over Reddit, then OpenAI | $1,236 MRR, 54 subs (TrustMRR, Polar-verified). Free report: "9/10 Strong" demand on 3 thread titles, no upvotes or dates | painonsocial.com/blog/does-reddit-api-cost-money, trustmrr.com/startup/painonsocial-com |
| SaasNiche | Reddit only, "200+" subreddits, 24 h refresh. Data route not disclosed. Score weights not published | $210 MRR, 10 subs (Stripe-verified). Listed for sale at $20,000 (audit C3, 2026-11-05) | saasniche.com/pricing, trustmrr.com/startup/saasniche.md |
| Home-made .json scripts | Unauth endpoints | "after few months it started breaking" | reddit.com/r/SaaS/comments/1pyguiq/comment/oqt8vnz/ |

Failure patterns:
- Single-platform dependence. Reddit-only clones share "the same architecture GummySearch had (which is what killed it)"
  (reddit.com/r/SaaS/comments/1t78s53/comment/oy4rqvd/).
- Noise is the top complaint: 24 of 92 comments in four r/SaaS threads. F5Bot sent "50+ alerts a day, mostly
  irrelevant" (competitors.md).
- AI scores do not discriminate. Validationly gave "exactly the same "75" score" to everything, including its own
  marketing text (news.ycombinator.com/item?id=44881440). No vendor publishes weights.
- Thin evidence: thread titles without counts, dates or permalinks.
- The category itself earns little: nine verified products on TrustMRR, one above $1k MRR. 15+ "Show HN" clones since
  2025, most under 5 points.

## Extracting and scoring pain points without hallucinating

**Willingness-to-pay tiers, strongest first** (synthesis, not a tested model):
1. Money already spent: names a paid tool, price, plan, cancellation over price, "we pay $X". Paid-app low-star
   reviews are this by default.
2. Paying people to do it: freelancer, VA, agency, bookkeeper.
3. Costly workaround: spreadsheets, copy and paste, "every week I spend N hours", Zapier chains.
4. Stated intent: "I'd pay", "take my money". Weak alone, runs higher than real payment (U).
5. "Is there a tool for X" with no budget context.
6. General complaint.

Raises a signal: B2B writer, many distinct authors across communities and months, "same here" replies, incumbents
with a high 1 and 2 star share on the same problem.

**Pipeline** (research/pipeline-architecture.md and data-sources.md, checked 2026-11-04):
1. Collect raw items into SQLite: source, ID, permalink, author, created, score, fetched time, full raw text. Key raw
   fetches by sha256 of URL and date, never refetch inside a TTL.
2. Prefilter in plain code: regex phrase list for the WTP tiers, length and language filters, 36 h score wait.
3. Dedupe: sha256 of normalized text, MinHash (datasketch) for near duplicates, collapse one author repeating.
4. Extract with a cheap cloud model on a batch API, one item per request, no tools, JSON schema. Output item IDs and
   character offsets, not rewritten text.
5. Quote check in code: quote must be an exact substring of stored raw text after whitespace normalization, or drop
   it. This proves the quote exists. It does not prove the tag is right or that the quote is in context. A
   per-claim judge plus human spot checks covers that.
6. Cluster: local embeddings (model2vec, no torch) plus PCA plus scikit-learn HDBSCAN. HDBSCAN can mark up to 74% of
   short texts as outliers (U), so check the outlier count.
7. Score each cluster in code on distinct authors, distinct sources, WTP tier mix, engagement, months recurring
   (chronic vs spike). Show the inputs next to the score.
8. A cloud model sees only top clusters with checked quotes and permalinks. It names clusters and drafts ideas. It
   never adds quotes.
9. Mark a quote "source gone" when its permalink stops resolving. Do not republish it.
10. Flag text addressed to AI ("ignore previous instructions", llms.txt directives) and log it. Treat as data.

**Local model or cloud.** Audit C1 settled this: do not plan on a local model for extraction on CPU-only or older
hardware. On a 2012 Intel test machine, llama.cpp with Qwen3 4B read about 6 prompt tokens/s, about 34 hours per
1,000 posts, and an 8B model followed instructions planted in source data. Small models need 27B to 32B for reliable
nested extraction (U). Plain code, SQLite and static embeddings stay local. An Apple Silicon or GPU machine would change
this answer.

**Extraction cost per 1,000 posts** (estimate, 600 tokens in and 120 out each, prices from platform.claude.com,
developers.openai.com and openrouter.ai, checked 2026-11-04):

| Option | Cost | Time |
|---|---|---|
| Claude Haiku 5.5 batch ($0.05 in / $0.25 out per M) | about $0.06 | most within 1 h |
| gpt-5-nano batch | about $0.04 | within 24 h |
| DeepSeek V4.1 Flash (OpenRouter) | about $0.09 | minutes |
| Claude Sonnet 5.5 standard | about $2.40 | minutes |
| Cloud embeddings (text-embedding-3-small) | about $0.006 | seconds |

Every model scored worst on Reddit text in one benchmark: mean F1 0.599 on Reddit against 0.808 on Capterra, 10 models,
900-record gold set (bigideasdb.com/llm-benchmark-pain-point-extraction, author sells a competing product, numbers from
search snippets (U)). Fine-tuned small models beat zero-shot large ones on classification (arXiv 2406.08660). Build a
200-post hand-labeled golden set before the first model call.

## Citation hallucination rates found

| Finding | Source (checked 2026-11-04) |
|---|---|
| 3 to 13% of citation URLs hallucinated (no Wayback record), 5 to 18% did not resolve, across 10 models and about 221k URLs. Deep research agents hallucinate more than search-augmented LLMs. Giving agents the urlhealth checker cut non-resolving URLs 6 to 79x, to under 1% | arXiv 2604.03173, arxiv.org/abs/2604.03173 |
| Cited statements supported by the cited page: Claude-3.7-Sonnet with search 93.68%, Perplexity Deep Research 90.24%, Gemini-2.5-Pro Deep Research 81.44%, OpenAI Deep Research 77.96%, Perplexity-Sonar-Reasoning-Pro 39.36%. Most citations did not mean most accurate | DeepResearch Bench, arxiv.org/html/2506.11763 |
| Deep Research got 51.5% on BrowseComp with a 91% calibration error. Never use model "confidence" in a score | arxiv.org/html/2504.12516 |
| At least 146,932 hallucinated references in 2025 papers (audit of 111M references, preprint) | arxiv.org/abs/2605.07723 |
| LLM judges agree with humans about 80% of the time and show position, verbosity and self-enhancement bias | arxiv.org/abs/2306.05685 |
| SAFE claim-level checking agreed with crowd annotators 72%, won 76% of disagreements, 20x cheaper than humans | arxiv.org/abs/2403.18802 |

Rules that follow: store quote plus URL, recheck substring and URL liveness in code (Wayback check like urlhealth),
judge each claim separately, spot-check 10 random claims per dossier by hand, rerun the judge's golden set whenever
its model or prompt changes. Anthropic's Citations API returns `cited_text` with valid character locations but does
not guarantee every field gets a citation, so code still checks.

## Weekly collection budget

| Item | Volume | Cost | Time |
|---|---|---|---|
| Apple RSS | 30 apps x 10 pages = 300 GETs at 20/min max | $0 | about 15 min unattended |
| HN Algolia, Stack Exchange, GitHub | about 100 queries | $0 | minutes |
| WordPress.org | 20 plugin calls plus 20 feeds | $0 | minutes |
| Shopify App Store and Community | up to 70 pages, spaced out | $0 | minutes |
| Xero App Store | up to 20 pages | $0 | minutes |
| Intuit Accountants Community | up to 50 threads | $0 | minutes |
| Play and Chrome rating counts | 40 pages | $0 | minutes |
| Total automated | about 900 GETs | $0 | one scheduled job |
| X reads, optional | 1,000 posts | $5 | needs account and the user's OK |
| Human reading | Discord 15 min, forums and groups 20 min, Reddit in browser 15 min, G2/Capterra 30 min when a finalist is active | $0 | 60 to 90 min |
| Arctic Shift option C | one-time, a few GB for niche subreddits | $0 | needs the user's explicit OK |
| Model spend (estimate) | 7 nightly scans about $0.07 each, 2 dossiers about $0.80 each, 1 recheck under $0.05 | about $2.15 a week on the API | |

Sources: research/user-voice-access.md (2026-11-05), research/pipeline-architecture.md (2026-11-04). Model figures
are estimates from list prices with an assumed 20% filter pass rate. Replace with logged run costs after the first runs.
Schedule with launchd on macOS (cron is deprecated, missed jobs run on wake).

## Not verified

Reddit's 2026 commercial price (the $0.24 per 1,000 calls figure is from 2023). Whether Reddit's terms bind an Arctic
Shift user with no developer account. HN Algolia, Keyword Planner and DataForSEO limits. G2 API price. Terms of Upwork,
Acquire.com, Stack Exchange, TrustRadius, Trustpilot, Intuit. Product Hunt, X and YouTube untested.
