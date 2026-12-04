# CleanScrape Review Data

App Store, Google Play, Steam, Shopify, AliExpress and Chrome Web Store reviews. A remote MCP server: Apify's hosted MCP server loaded with 5 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/app-store-reviews-scraper,cleanscrape/steam-reviews-scraper,cleanscrape/shopify-reviews-scraper,cleanscrape/aliexpress-reviews-scraper,cleanscrape/chrome-web-store-reviews-scraper
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-reviews "https://mcp.apify.com/?tools=cleanscrape/app-store-reviews-scraper,cleanscrape/steam-reviews-scraper,cleanscrape/shopify-reviews-scraper,cleanscrape/aliexpress-reviews-scraper,cleanscrape/chrome-web-store-reviews-scraper"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-reviews": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/app-store-reviews-scraper,cleanscrape/steam-reviews-scraper,cleanscrape/shopify-reviews-scraper,cleanscrape/aliexpress-reviews-scraper,cleanscrape/chrome-web-store-reviews-scraper"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [App Store Reviews & Google Play Reviews Scraper (Play Store)](https://apify.com/cleanscrape/app-store-reviews-scraper) | `cleanscrape/app-store-reviews-scraper` | Export App Store reviews and Google Play Store reviews for iOS and Android feedback analysis. |
| [Steam Reviews Scraper for Steam Game Reviews and Store Data](https://apify.com/cleanscrape/steam-reviews-scraper) | `cleanscrape/steam-reviews-scraper` | Steam reviews scraper: export Steam game reviews with playtime, votes, language, refunds, Steam Deck, hardware and developer replies. |
| [Shopify Product Reviews Scraper for Judge.me and Okendo](https://apify.com/cleanscrape/shopify-reviews-scraper) | `cleanscrape/shopify-reviews-scraper` | Export Judge.me reviews and Okendo reviews from Shopify product, collection or store links. |
| [AliExpress Reviews Scraper for Product Feedback and Photos](https://apify.com/cleanscrape/aliexpress-reviews-scraper) | `cleanscrape/aliexpress-reviews-scraper` | AliExpress reviews scraper: every review of the products you paste or search, with star rating, text and translation, photos, buyer country, date, variant and helpful votes, plus each product's rating summary. |
| [Chrome Web Store Reviews Scraper and Chrome Extension Data](https://apify.com/cleanscrape/chrome-web-store-reviews-scraper) | `cleanscrape/chrome-web-store-reviews-scraper` | Chrome Web Store reviews of any extension: rating, text, date, helpful votes, version, language and the developer's reply, plus each extension's users, rating, version and permissions. |

## Try asking

- Get the newest 1- and 2-star Google Play reviews of Duolingo in the US and group them by complaint.
- What do Steam players say about Hollow Knight: Silksong in the last 30 days?
- Summarise the developer replies in the Chrome Web Store reviews of Bitwarden.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
