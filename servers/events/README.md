# CleanScrape Events Data

Luma events by city, trade show exhibitor lists and official economic release dates. A remote MCP server: Apify's hosted MCP server loaded with 3 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/luma-events-scraper,cleanscrape/event-exhibitor-monitor,cleanscrape/economic-calendar-api
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-events "https://mcp.apify.com/?tools=cleanscrape/luma-events-scraper,cleanscrape/event-exhibitor-monitor,cleanscrape/economic-calendar-api"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-events": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/luma-events-scraper,cleanscrape/event-exhibitor-monitor,cleanscrape/economic-calendar-api"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Luma Events Scraper for Cities, Calendars and Hosts](https://apify.com/cleanscrape/luma-events-scraper) | `cleanscrape/luma-events-scraper` | Luma events scraper: upcoming events by city and category, calendar or event link, with times, venue, price, sold-out state, guest counts, hosts and their public social links, plus an organizers table and new or changed events since the last run. |
| [Map Your Show Exhibitor List Scraper for Trade Shows](https://apify.com/cleanscrape/event-exhibitor-monitor) | `cleanscrape/event-exhibitor-monitor` | Export trade show exhibitor lists from Map Your Show (MapYourShow): companies, booths, and optional websites and addresses where shown. |
| [Economic Calendar Scraper for Official Release Dates](https://apify.com/cleanscrape/economic-calendar-api) | `cleanscrape/economic-calendar-api` | Economic calendar from official sources: release dates and times for CPI, jobs, GDP, retail sales, FOMC and central bank rate decisions in the US, euro area, UK, Canada and Australia. |

## Try asking

- List AI and tech events in New York on Luma for the next two weeks.
- When are the next US CPI and jobs report releases?

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
