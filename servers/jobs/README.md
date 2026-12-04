# CleanScrape Job Data

Job listings from Google Jobs and company career sites like Workday, Greenhouse and Lever. A remote MCP server: Apify's hosted MCP server loaded with 2 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/google-jobs-scraper,cleanscrape/career-site-jobs-scraper
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-jobs "https://mcp.apify.com/?tools=cleanscrape/google-jobs-scraper,cleanscrape/career-site-jobs-scraper"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-jobs": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/google-jobs-scraper,cleanscrape/career-site-jobs-scraper"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Google Jobs Scraper for Job Search and Job Listings API](https://apify.com/cleanscrape/google-jobs-scraper) | `cleanscrape/google-jobs-scraper` | Scrape Google Jobs in 36 supported countries for job search and job postings: titles, companies, locations, available salary figures, descriptions, highlights and direct apply links. |
| [Career Site Job Listings from Workday, Greenhouse and Lever](https://apify.com/cleanscrape/career-site-jobs-scraper) | `cleanscrape/career-site-jobs-scraper` | Career site job listings straight from company career pages on Workday, Greenhouse, Lever, Ashby, Workable, Recruitee, Personio and Teamtailor. |

## Try asking

- Find data engineer jobs in Berlin posted this week, with salary where shown.
- List every open role on the Greenhouse career site of a company I give you.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
