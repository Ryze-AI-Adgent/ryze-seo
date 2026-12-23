---
name: seo-keyword-research
description: 'Finds keywords for a topic or site with Google search volumes, removes the ones that do not fit, groups the rest by page, and shows which pages to improve and which to create. Use when asked "find keywords for my site", "keyword research for this topic", "what should I rank for", "build a keyword plan". To plan one page in detail, use seo-content-brief.'
---

# SEO keyword research

The user gets a page plan: which keyword group goes to which page, and what to do first.

## Before you start

- Ask in one message for what is missing: the topic or 1 to 10 starting keywords, the site, what the business sells and does not sell, the country and the language.
- Optional: an export from an SEO tool with difficulty scores, or competitor keywords.
- Use the last 90 days of Search Console, ending 3 days ago. State the exact dates and the country of the volumes.
- This skill only reads data. It changes nothing.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. If the user has several workspaces, call `ryze_list_workspaces` first and ask which one.
2. If `google_ads` or `google_search_console` is missing, call `ryze_create_connection_link` for it and give the user the link, or work from files. If a tool says a plan is needed, say so once and offer files.
3. `google_ads_list_accounts`. If several, ask which one. For a manager account, call `google_ads_list_manager_clients` and pass both `account_id` and `manager_account_id` later.
4. `google_ads_get_keyword_ideas` with the starting `keywords` (up to 20), the site page as `url`, and `limit` 200. **The default market is the United States in English.** For another market pass Google's `location_ids` and `language_id`. If you are not sure of an id, ask the user to check it in Google's list of location ids. Do not guess.
5. `google_ads_get_keyword_metrics` for the user's own list, up to 100 keywords per call, same market.
6. `gsc_list_sites`, then `gsc_get_search_performance` with `["query","page"]`, `query_contains` set to the main word of the topic, `limit` 1000. Repeat for a second word if the topic has two names.

If an answer says `incomplete`, use a narrower word or a smaller limit. A missing row is not a zero.

**From files.** Keyword Planner export (keyword, average monthly searches, competition, top of page bid) and Search Console export (query, page, clicks, impressions, position). A plain keyword list also works, but then volumes are "no data".

## Checks

1. **Remove what does not fit.** Put these in a separate list with the reason: other companies' brands, jobs, services the business does not offer, wrong country or language. They are ideas for negative keywords in ads.
2. **Do not count volume twice.** Singular and plural, word order and spelling are usually one demand. Use the largest value in such a set, never the sum. A returned 0 for volume or bid can mean that Google has no figure, so write "no data".
3. **Intent.** Buy, price, model name: product or category page. Best, vs, alternative, review: comparison page. How, what, why: guide. Do not mix two intents on one page.
4. **Group by page.** One group is one page. If the user pastes the top 10 results for two keywords, put them together when at least 4 addresses match (rule of thumb). Without results, group only close wording and label it "grouped by wording".
5. **Find the current page.** Use the query and page rows. Never guess an address. If there is no row, write "none found".
6. **Chance to win.**
   - Position 1 to 3: already winning. No new page.
   - Position 4 to 20: high. Improve the page that ranks.
   - No position: unknown, unless the user gave difficulty scores. Compare scores only inside one tool.

   Google Ads `competition` shows how many advertisers bid. It is not SEO difficulty.
7. **Order.** Business fit first (3: the product is the answer, 2: close, 1: awareness only), then chance, then volume. Tell the user this rule.

## Output

Start with 2 to 3 sentences: how many keywords were kept, how many groups, and the first three to work on with the reason. Then one table, at most 20 rows:

| Group (main keyword) | Intent | Action and page | Monthly searches | Current position | Fit | Chance | Supporting keywords |
|---|---|---|---|---|---|---|---|

Action is "improve" with the address, or "create". Add the top of page bid if it helps to compare groups: it shows what advertisers pay for a click, not what the site will earn.

Then list the groups that already win and the removed keywords by reason. End with up to three next steps, each with the group, its searches and the page.

## Limits

- The server has no SEO difficulty, competitor rankings, backlinks or search result pages. Accept an export or pasted results. Without them, say the chance is unknown.
- Volumes are averages for the chosen market. The tool does not return a month by month trend.
- Search Console impressions are the site's own views, not search volume. Show them in a separate column.
- Volume is not a traffic forecast. Do not promise visits.
- Never fill in a volume from memory.
