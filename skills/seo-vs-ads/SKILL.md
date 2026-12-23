---
name: seo-vs-ads
description: 'Matches Google Ads search terms with Search Console queries for the same dates. Shows paid terms where the site already ranks high, paid terms that convert but have no organic page, and a safe way to test spending less. Use when asked "am I paying for clicks I could get for free", "SEO vs ads overlap", "should I bid on my brand", "which ad keywords need an SEO page". Reads only, never changes ads.'
---

# SEO vs ads

The user gets two lists: ad spend worth testing, and pages worth writing.

## Before you start

- Ask for the brand names and, if known, the target cost per conversion.
- Use the last 90 days, ending 3 days ago, for both sources. The dates must be the same. State them.
- This skill only reads data. It writes a test plan and does not change bids, keywords or budgets.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. If the user has several workspaces, call `ryze_list_workspaces` first and ask which one. Both `google_ads` and `google_search_console` are needed. If one is missing, call `ryze_create_connection_link` for it and give the user the link, or use a file for that half. If a tool says a plan is needed, say so once and offer files.
2. `google_ads_list_accounts`. If several, ask which one. For a manager account, use `google_ads_list_manager_clients` and pass both `account_id` and `manager_account_id`.
3. `google_ads_list_conversion_actions`, to see what counts as a conversion.
4. `google_ads_list_campaigns` for the channel type, and `google_ads_get_performance` with `level` `campaign` for spend.
5. `google_ads_get_search_terms` with `limit` 1000.
6. `gsc_list_sites`, then `gsc_get_search_performance` with `["query"]`, `limit` 1000. If the ads run in one country only, use `["query","country"]` and keep that country.
7. For each costly or converting term without an organic row, call `gsc_get_search_performance` again with `query_contains` and `["query","page"]`, and keep the exact term. Do this for up to 20 terms.

If an answer says `incomplete`, narrow the request. A missing row is not a zero.

**From files.** Google Ads search terms report (term, campaign, cost, clicks, conversions) and Search Console queries export (query, clicks, impressions, position) for the same dates.

**Match the two.** Lower case, trim spaces, exact text. First add up the rows of one term across campaigns and ad groups. Calculate cost per conversion from the sums.

## Checks

1. **Tracking first.** If no conversion action counts, or the account shows no conversions at all, say so and do not judge terms by conversions.
2. **Coverage.** Compare the cost of the returned terms with the cost of Search campaigns. Say what share you can see. The rest is "not checked".
3. **Enough data.** Judge a term only with at least 20 paid clicks and 100 organic impressions (rule of thumb).
4. **Brand terms.** Keep them apart. Never advise cutting them automatically: competitors may bid on the brand. Ask the user to search the brand and paste what ads appear.
5. **Paid and ranking high.** Non-brand terms with organic position 3 or better and ad cost. This is a test, not a cut. The ad cost is the most that could be saved, not the expected saving, because some paid clicks will not move to the free result.
6. **Paid and converting, no organic page.** Terms with conversions and an organic position worse than 10, or not found after step 7. These are the best ideas for new or better pages, because people already convert after this search.
7. **Ranking high, no ads.** Non-brand queries at position 3 or better that are not in the search terms. Mention them only if the user wants more volume. Do not say that they convert: Search Console has no conversions.

## Output

Start with 2 to 3 sentences: the ad cost on non-brand terms where the site already ranks in the top 3, the number of terms, and the best page idea. Call the cost "up to", never "savings".

**Spend to test**

| Term | Campaign | Ad cost | Conversions | Cost per conversion | Organic position | Organic clicks |
|---|---|---|---|---|---|---|

**Pages to write or improve**

| Term | Conversions | Ad cost | Organic position | Current page or "none found" |
|---|---|---|---|---|

At most 10 rows each. Then the test plan:

1. Pick a few non-brand terms from the first table.
2. Before the start, agree the limit: how many conversions the user can lose before stopping.
3. Lower the bid or pause the term for 2 to 4 weeks. The user does this.
4. Compare paid and organic results together with the same number of weeks before. Judge by conversions or revenue, not by clicks.
5. If the total falls past the limit, switch the ads back on.

End with up to three next steps with amounts.

## Limits

- Matching by exact text misses close variants. Say so.
- Organic position is an average over devices, places and days. Ads may run in only some of them.
- Search Console has no conversions per query, so organic value per term is unknown.
- The server does not show who else bids on a term, the search result page or competitor rankings. Accept a screenshot or an auction insights export.
- Never give a percentage of clicks that would return for free. Only the test can show it.
