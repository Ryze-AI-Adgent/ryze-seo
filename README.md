# SEO by Ryze AI

Ask your AI assistant about your site and get answers from your own search data. This plugin reviews the health of your site, finds keywords worth a page, compares your Google positions between two periods, writes content briefs, and shows where search ads and free results overlap. Every answer starts with the main point, shows the numbers and dates behind it, and says what was not checked. If a review finds a weak page title or description, the assistant can update it in WordPress or Shopify after you approve the exact text.

## What you can ask

- "Audit my site and tell me what to fix first."
- "Find keywords for garden furniture in the UK and group them by page."
- "How did my rankings change this month?"
- "Write a content brief for the keyword 'how to clean a wool rug'."
- "Which ad keywords do I pay for while my site already ranks in the top 3?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `seo-site-audit` | "Do an SEO health check" | One ranked fix list, with optional title and description updates |
| `seo-keyword-research` | "What should I rank for?" | Keyword groups with volumes, and a page to improve or create for each |
| `seo-rank-tracking` | "What moved this month?" | Positions and clicks before and after, sorted by clicks |
| `seo-content-brief` | "Outline an article for this keyword" | A brief with intent, outline, questions, facts to collect and internal links |
| `seo-vs-ads` | "Am I paying for clicks I could get for free?" | Ad spend to test, pages to write, and a test plan |

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and Google Search Console connected in it. Google Ads adds search volumes and is needed for `seo-vs-ads`. Google Analytics 4 adds results from organic visits. WordPress or Shopify lets the assistant read your existing pages and update titles.
- **For files:** exports from Search Console, Keyword Planner, Google Ads or your SEO tool, as CSV, Excel or pasted tables. No account is needed.

The plugin has no backlink data, competitor rankings or live search result pages. You can add an export or paste results, and the assistant will use them.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
