# CleanScrape Google Data

Google Trends, Trending Now, News, Shopping, Flights and Hotels data. A remote MCP server: Apify's hosted MCP server loaded with 6 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/google-trends-scraper,cleanscrape/google-trends-trending-now,cleanscrape/google-news-scraper,cleanscrape/google-shopping-scraper,cleanscrape/google-flights-scraper,cleanscrape/google-hotels-scraper
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-google "https://mcp.apify.com/?tools=cleanscrape/google-trends-scraper,cleanscrape/google-trends-trending-now,cleanscrape/google-news-scraper,cleanscrape/google-shopping-scraper,cleanscrape/google-flights-scraper,cleanscrape/google-hotels-scraper"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-google": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/google-trends-scraper,cleanscrape/google-trends-trending-now,cleanscrape/google-news-scraper,cleanscrape/google-shopping-scraper,cleanscrape/google-flights-scraper,cleanscrape/google-hotels-scraper"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Google Trends Scraper API for Interest Over Time](https://apify.com/cleanscrape/google-trends-scraper) | `cleanscrape/google-trends-scraper` | Compare Google Trends keywords for SEO and seasonal research. |
| [Google Trends Trending Now Scraper for Trending Searches](https://apify.com/cleanscrape/google-trends-trending-now) | `cleanscrape/google-trends-trending-now` | Export Google Trends Trending now for any country: every trending search with search volume, growth percent, start time, active or ended, categories and related searches. |
| [Google News Scraper and RSS Feed Reader](https://apify.com/cleanscrape/google-news-scraper) | `cleanscrape/google-news-scraper` | Search Google News in 87 country and language editions, or read RSS, Atom and JSON publisher feeds. |
| [Google Shopping Scraper and Price Tracker](https://apify.com/cleanscrape/google-shopping-scraper) | `cleanscrape/google-shopping-scraper` | Scrape Google Shopping prices by product name, model or barcode: price, original price, store, condition, delivery, rating and reviews. |
| [Google Flights Scraper and Fare Tracker](https://apify.com/cleanscrape/google-flights-scraper) | `cleanscrape/google-flights-scraper` | Scrape Google Flights fares by route and date: prices, airlines, flight numbers, stops, layovers, times with time zones, CO2 and Google's price level. |
| [Google Hotels Scraper for Google Travel Hotel Prices](https://apify.com/cleanscrape/google-hotels-scraper) | `cleanscrape/google-hotels-scraper` | Export Google Travel hotel prices from Google Hotels: nightly and total prices plus organic booking offers for your dates, adults and currency. |

## Try asking

- Compare Google Trends interest in "padel" and "pickleball" in Spain over the last 5 years.
- What is trending on Google in Germany right now?
- Find the cheapest nonstop flights from Helsinki to Tokyo in March.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
