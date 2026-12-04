# CleanScrape SEO Tools

Google People Also Ask with AI Overviews, Google Trends and bulk Lighthouse audits. A remote MCP server: Apify's hosted MCP server loaded with 3 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/google-people-also-ask-scraper,cleanscrape/google-trends-scraper,cleanscrape/lighthouse-audit
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-seo "https://mcp.apify.com/?tools=cleanscrape/google-people-also-ask-scraper,cleanscrape/google-trends-scraper,cleanscrape/lighthouse-audit"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-seo": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/google-people-also-ask-scraper,cleanscrape/google-trends-scraper,cleanscrape/lighthouse-audit"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Google People Also Ask Scraper with Related Searches](https://apify.com/cleanscrape/google-people-also-ask-scraper) | `cleanscrape/google-people-also-ask-scraper` | People Also Ask scraper for Google: export PAA questions with Google's AI Overview answer, the top result and related searches for any keyword. |
| [Google Trends Scraper API for Interest Over Time](https://apify.com/cleanscrape/google-trends-scraper) | `cleanscrape/google-trends-scraper` | Compare Google Trends keywords for SEO and seasonal research. |
| [Bulk Lighthouse Audit as a PageSpeed Insights Alternative](https://apify.com/cleanscrape/lighthouse-audit) | `cleanscrape/lighthouse-audit` | Bulk Lighthouse audit for many pages: performance, accessibility, best practices, SEO and agentic-browsing scores, Core Web Vitals, top fixes, HTML reports and screenshots, mobile and desktop. |

## Try asking

- Get the People Also Ask questions and AI Overview answers for "best running shoes".
- Run a mobile Lighthouse audit on these 20 pages and list the top fixes.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
