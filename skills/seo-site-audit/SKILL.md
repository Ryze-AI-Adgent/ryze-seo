---
name: seo-site-audit
description: 'Reviews the overall SEO health of a site from Search Console and Google Analytics: search trend, state of the main pages, losing pages, weak titles, and which organic visits bring results. Gives one ranked fix list and can update page titles and descriptions in WordPress or Shopify after approval. Use when asked "audit my site", "SEO health check", "what should I fix first for SEO", "are my page titles good". For one sudden drop or one missing page, use a Search Console skill if installed.'
---

# SEO site audit

The user gets one ranked list of what to fix first, with numbers.

## Before you start

- Ask for the site address and brand names.
- Compare the last 90 days, ending 3 days ago, with the 90 days before. State the dates.
- This skill reads first and changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. If the user has several workspaces, call `ryze_list_workspaces` first and ask which one.
2. If Search Console is missing, call `ryze_create_connection_link` with provider `google_search_console` and give the user the link, or work from files. If a tool says a plan is needed, say so once and offer files.
3. `gsc_list_sites`. If several properties cover the site, ask which one. Prefer one that starts with `sc-domain:`.
4. `gsc_get_search_performance` for each period: without `dimensions` for totals, then `["query"]` and `["page"]` with `limit` 1000. For the current period also `["query","page"]`.
5. `gsc_list_sitemaps`, then `gsc_inspect_url` for up to 10 pages: the top 5 by clicks and the 5 that lost most.
6. If Analytics is connected: `ga4_list_properties` (several: ask), `ga4_list_key_events`, then `ga4_run_report` for each period with dimensions `landingPage` and `sessionDefaultChannelGroup`, metrics `sessions`, `keyEvents` and `totalRevenue`, `limit` 500. Use only the "Organic Search" rows.

If an answer says `incomplete`, or `row_count` is larger than the rows you got, narrow the request. A missing row is not a zero.

**From files.** Search Console Performance export with both periods compared (queries, pages, dates). Useful extras: Page indexing, a crawl with titles, organic landing pages from Analytics.

## Checks

1. **Main pages.** From the inspections, flag a page that is not indexed (`coverage_state`), blocked by robots.txt, failed to load, or where `google_canonical` differs from `user_canonical`. These come first. Also flag sitemaps with errors.
2. **Trend.** Compare clicks and impressions from the totals call, not from added rows. Split queries into brand (contains the brand name) and non-brand.
3. **Losing pages.** Flag pages that lost at least 30% and at least 20 clicks (rule of thumb). Possible cause:
   - fewer impressions, same position: lower demand;
   - position worse by more than 1: rankings slipped;
   - same impressions and position, lower CTR: the title or the result page changed.
4. **Titles and descriptions.** Take non-brand queries with 100 or more impressions and group them by position: 1 to under 2, 2 to under 3, 3 to under 4, 4 to under 6, 6 to 10. Find the median CTR of each group. Flag a query with 200 or more impressions and a CTR below half its median (rule of thumb). Skip groups with fewer than 3 queries. Then read the current title and compare it with the query.
5. **Near the top.** Non-brand queries at position 4 to 20 with 100 or more impressions. List the 5 largest and the page for each.
6. **Results from organic visits.** Only if key events exist. Compare key events per session of each page with the site's organic average. Flag pages with many visits and few results.

**To read current titles:** in WordPress, find the page with `wordpress_list_pages` or `wordpress_list_posts` and open it with `wordpress_get_post` (`type` is `page` or `post`). In Shopify, use `shopify_list_products`, `shopify_list_collections`, `shopify_list_articles` or `shopify_list_pages`. If the search title is not returned, ask the user to paste it.

## Output

Start with 2 to 3 sentences: is search traffic healthy, and what is the main problem. Then one table of up to 10 rows:

| Priority | Page or query | What the data shows | Possible cause | Fix |
|---|---|---|---|---|

Then "Not checked" with the reason, and up to three next steps with the clicks they concern.

## Changes

Only search titles and meta descriptions, only where check 4 led to them.

1. Show the site, the page address, and the old and new title and description. Say that the live site changes at once, at no ad cost.
2. Wait for a clear yes for each page.
3. WordPress: `wordpress_update_seo` with the `id` and `type`. It needs Yoast or Rank Math with the Ryze SEO bridge turned on. If it refuses, give the text to paste. Do not use the post or page update tools instead: they change the visible headline.
4. Shopify: `shopify_update_product_seo`, `shopify_update_collection_seo`, `shopify_update_article_seo` or `shopify_update_page_seo`. The home page must be edited in the store admin.
5. Read the values back with the tools named under Checks and show them. Keep the old text so it can be restored. A field that was empty can only be emptied again in the site admin.

## Limits

- No backlinks, competitor rankings, search result pages, page speed or crawl. Accept exports.
- Inspections cover up to 10 pages, not the whole site.
- Under 300 clicks per period, call findings about single queries thin.
- Google may show its own title or description in results.
