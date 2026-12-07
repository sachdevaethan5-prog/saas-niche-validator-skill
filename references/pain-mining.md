# Pain mining: counting a niche's pain from live posts with plain code

Use this in stage 4 before the pain-points agent searches by hand, whenever the mining tool is available: the
saas-niche project on the Mac Mini. It pulls straight from the live Arctic Shift API and Hacker News, costs no model
usage, covers full history, and checks every quote in code. Without the tool, the pain-points agent collects by hand as the [niche agent brief](../assets/niche-agent-brief.md) says.

## Run

1. Copy the [niche config](../assets/niche-config.json) to `pipeline/config/niches/<slug>.json` in the saas-niche
   project and fill it:
   - `keywords`: case-insensitive regexes for the words buyers use, not the founder's words. Include codes,
     acronyms, form names and the law or vendor change behind the pain. Wrap short acronyms in `\b`.
   - `since`: the month the pain could first appear.
   - `subreddits`: where buyers talk. Every month is fetched live, so a long `since` on a busy subreddit is slow.
   - `competitors`: every product from the competitor teardown, plus `Excel` and `ChatGPT` to catch homemade
     workarounds.
2. From the project root, in the background for anything longer than a few months:

   ```bash
   ~/.local/bin/node pipeline/bin/niche.mjs mine --niche pipeline/config/niches/<slug>.json
   ```

   `--until YYYY-MM` stops early. `--archive` reads months already in the Google Drive archive instead of fetching
   them, for when the live site is down or too slow. Logs go to `data/logs/`.
3. The report lands at `research/niches/<slug>/signal-<date>.md`. Every matched row, including ones left out of the
   report, is in `data/mine/<slug>-<date>.json`.
4. Open 20 random rows in the JSON before trusting any count. If more than a few are off-topic, tighten `keywords` or
   add `exclude` patterns and rerun. Write the on-topic share into the pain-points file.
5. The pain-points agent then does what code cannot: codes themes from the rows and counts distinct authors per theme,
   drops vendor accounts selling a fix, and reads the forums Arctic Shift does not cover (vendor communities, review
   sites read by a human).

## Reading the report

- Distinct authors is the number to quote. Matches count one person posting ten times.
- The by-month table is the trend. A spike around a deadline or vendor change that then falls marks a seasonal or
  one-time pain. Steady counts mark a lasting one.
- Pain patterns run from money spent and switching (strongest) to plain complaints (weakest), counted as distinct
  authors.
- Tool mentions show who already holds the buyer and how often a spreadsheet or chat model is the workaround, which
  feeds gate G6.
- Rows that look like instructions to an AI are counted and left out of the quotes.

## Limits

- Keyword matching misses posts that describe the problem in other words and catches some off-topic ones. Step 4 is
  not optional.
- Scores on items from the last few days have not settled.
- The live site is slow on busy subreddits and times out while an archive download runs. Do not run two mining runs
  at once. Live data can change between runs (deleted posts, new scores), so note the run date with every count.
- Arctic Shift breaks Reddit's written policy, accepted by the founder for private research only. Reddit text stays in
  research files, never in a product, a public page or a post.
