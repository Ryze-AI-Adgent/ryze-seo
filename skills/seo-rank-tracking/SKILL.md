---
name: seo-rank-tracking
description: 'Keyword rank tracking with Ryze AI: compare average Google positions between two periods in Search Console, and see which keywords moved up, moved down, appeared or are missing. Works for a fixed keyword list or the whole site. Use when asked "how are my rankings", "what moved this month", "track these keywords", "did the update change my positions". To plan what to rank for, use seo-keyword-research.'
---

# SEO rank tracking

The user gets a before and after table of positions, sorted by the clicks that changed.

## Before you start

- Ask for the keywords to track, if the user has a list. Without one, use all queries that the site shows for.
- Ask for the brand name and the main country if they are not clear.
- Default: the last 28 days, ending 3 days ago, against the 28 days before. If the user names an event, take equal periods on both sides of that date, in full weeks. State the exact dates.
- This skill only reads data. It changes nothing.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. If the user has several workspaces, call `ryze_list_workspaces` first and ask which one.
2. If Search Console is missing, call `ryze_create_connection_link` with provider `google_search_console` and give the user the link, or work from files. If a tool says a plan is needed, say so once and offer files.
3. `gsc_list_sites`. If several properties cover the site, ask which one, and use the same one for both periods.
4. `gsc_get_search_performance` for each period: without `dimensions` for totals, then `["query"]` and `["query","page"]`, both with `limit` 1000.
5. For a keyword list, make one call per keyword and period with `query_contains` and `["query","page"]`. Keep only the exact keyword, because the filter also returns longer searches.
6. If one country matters, use `["query","country"]` and keep its rows. There is no country filter.
7. For the 3 to 5 most important falls, call it with `["query","date"]` and `query_contains` across both periods to see when the move began.

If an answer says `incomplete`, narrow the request. A missing row is not a zero.

**From files.** Search Console Performance export with "Compare" on: query, clicks, impressions, CTR and position for both periods. Two exports with the same filters also work. A rank tracker export works too, but never mix its positions with Search Console positions in one table.

## Checks

1. **Same basis.** Same property, same country, equal length, no unfinished days. If not, fix this first.
2. **Enough data.** Judge a keyword only with at least 50 impressions in both periods (rule of thumb). Below that write "too little data".
3. **Moves.** A change of 2 or more positions counts as a move (rule of thumb). A lower number is better. Sort by change in clicks, not in positions: 4 to 7 on a busy keyword matters more than 40 to 80 on a quiet one.
4. **Ranking or demand.** Clicks down with the same position means fewer searches or a lower CTR, not a lost ranking. Check impressions and CTR before you call it a fall.
5. **New and missing.** A keyword in one period only is "new" or "missing". Lists stop at 1,000 rows, so check important ones with `query_contains` in the other period before you call them lost.
6. **Page changed.** If a different page now gets most of the impressions for a keyword, show both addresses. This can explain a move.
7. **Brand and non-brand.** Show them separately. Brand positions are usually near 1 and hide other moves.
8. **Do not judge by the site average.** When a site starts to show for more searches at low positions, its average position gets worse while clicks grow.
9. **Events.** If the user asks about an update or a site change, show the daily positions around that date. A match in time is a possible cause, not proof.

## Output

Start with 2 to 3 sentences: up or down overall in clicks, how many keywords moved each way, and the most important move. Then two tables, at most 10 rows each:

**Moved up and moved down**

| Keyword | Page | Position before | Position now | Clicks before | Clicks now | Impressions before | Impressions now |
|---|---|---|---|---|---|---|---|

**New and missing**

| Keyword | Status | Position | Impressions | Checked again? |
|---|---|---|---|---|

For a fixed list, show every keyword, including "no data". End with up to three next steps, each with the page and the clicks involved.

If the user wants to repeat this, tell them to save the table and the keyword list and paste them next time. The skill keeps nothing between chats.

## Limits

- Position is an average over the searches where the site was shown. It is not a live check from one city or device.
- The data is 2 to 3 days old. Today's position is not available.
- Keywords where the site was never shown have no position. That is "no data", not position 100.
- The server has no competitor positions or search result pages, so it cannot show who moved ahead. The user can paste the current top results.
- Query rows can add up to less than the site total. Use the total from the call without dimensions.
