# CleanScrape App Store Data

App Store and Google Play search, top charts by country and app reviews. A remote MCP server: Apify's hosted MCP server loaded with 3 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/app-store-google-play-search-scraper,cleanscrape/app-store-google-play-top-charts,cleanscrape/app-store-reviews-scraper
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-app-stores "https://mcp.apify.com/?tools=cleanscrape/app-store-google-play-search-scraper,cleanscrape/app-store-google-play-top-charts,cleanscrape/app-store-reviews-scraper"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-app-stores": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/app-store-google-play-search-scraper,cleanscrape/app-store-google-play-top-charts,cleanscrape/app-store-reviews-scraper"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [App Store Search and Google Play Search Scraper](https://apify.com/cleanscrape/app-store-google-play-search-scraper) | `cleanscrape/app-store-google-play-search-scraper` | App Store search and Google Play search by keyword: apps in store order with app details: rating, number of ratings, installs, price, category, version, update date and developer contact. |
| [App Store Top Charts and Google Play App Rankings](https://apify.com/cleanscrape/app-store-google-play-top-charts) | `cleanscrape/app-store-google-play-top-charts` | App Store top charts and Google Play app rankings: top free, paid and grossing by country and category, with rating, installs, price and rank changes between runs. |
| [App Store Reviews & Google Play Reviews Scraper (Play Store)](https://apify.com/cleanscrape/app-store-reviews-scraper) | `cleanscrape/app-store-reviews-scraper` | Export App Store reviews and Google Play Store reviews for iOS and Android feedback analysis. |

## Try asking

- Which games are top grossing on iPhone in Japan, Brazil and Germany today?
- Find the top 20 meditation apps on Google Play in the UK with their ratings and installs.
- Compare the rank changes of fitness apps in the US App Store since yesterday.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
