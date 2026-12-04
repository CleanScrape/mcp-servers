# CleanScrape E-commerce Data

Google Shopping prices, TikTok Shop products, Whatnot listings and sellers, product reviews. A remote MCP server: Apify's hosted MCP server loaded with 6 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/google-shopping-scraper,cleanscrape/tiktok-shop-product-scraper,cleanscrape/whatnot-scraper,cleanscrape/whatnot-seller-tracker,cleanscrape/shopify-reviews-scraper,cleanscrape/aliexpress-reviews-scraper
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-ecommerce "https://mcp.apify.com/?tools=cleanscrape/google-shopping-scraper,cleanscrape/tiktok-shop-product-scraper,cleanscrape/whatnot-scraper,cleanscrape/whatnot-seller-tracker,cleanscrape/shopify-reviews-scraper,cleanscrape/aliexpress-reviews-scraper"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-ecommerce": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/google-shopping-scraper,cleanscrape/tiktok-shop-product-scraper,cleanscrape/whatnot-scraper,cleanscrape/whatnot-seller-tracker,cleanscrape/shopify-reviews-scraper,cleanscrape/aliexpress-reviews-scraper"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Google Shopping Scraper and Price Tracker](https://apify.com/cleanscrape/google-shopping-scraper) | `cleanscrape/google-shopping-scraper` | Scrape Google Shopping prices by product name, model or barcode: price, original price, store, condition, delivery, rating and reviews. |
| [TikTok Shop Scraper API for Products, Prices and Sales](https://apify.com/cleanscrape/tiktok-shop-product-scraper) | `cleanscrape/tiktok-shop-product-scraper` | Find TikTok Shop US products with TikTok Shop search, or compare product links. |
| [Whatnot Scraper for Listings and Live Shows](https://apify.com/cleanscrape/whatnot-scraper) | `cleanscrape/whatnot-scraper` | Scrape Whatnot listings with prices and seller stats, or live and upcoming shows with viewers, by keyword or category. |
| [Whatnot Seller Tracker for Top Sellers and Sales](https://apify.com/cleanscrape/whatnot-seller-tracker) | `cleanscrape/whatnot-seller-tracker` | Track Whatnot sellers: top sellers per category from Whatnot's own leaderboard, exact items sold, sales per day since your last check, followers, rank changes, rating, shipping time, bio links and next show. |
| [Shopify Product Reviews Scraper for Judge.me and Okendo](https://apify.com/cleanscrape/shopify-reviews-scraper) | `cleanscrape/shopify-reviews-scraper` | Export Judge.me reviews and Okendo reviews from Shopify product, collection or store links. |
| [AliExpress Reviews Scraper for Product Feedback and Photos](https://apify.com/cleanscrape/aliexpress-reviews-scraper) | `cleanscrape/aliexpress-reviews-scraper` | AliExpress reviews scraper: every review of the products you paste or search, with star rating, text and translation, photos, buyer country, date, variant and helpful votes, plus each product's rating summary. |

## Try asking

- Compare Google Shopping prices for "Sony WH-1000XM5" across stores in the US.
- Who are the top Whatnot sellers in Pokémon cards this week?
- Find best-selling TikTok Shop beauty products under $20.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
