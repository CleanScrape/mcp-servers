# CleanScrape Tennis and Sports Data

Tennis results, match stats, ATP and WTA rankings, betting odds, ESPN scores and injuries. A remote MCP server: Apify's hosted MCP server loaded with 4 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/tennis-match-data,cleanscrape/tennis-rankings-scraper,cleanscrape/tennisexplorer-scraper,cleanscrape/espn-sports-scores-injury-reports
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-sports "https://mcp.apify.com/?tools=cleanscrape/tennis-match-data,cleanscrape/tennis-rankings-scraper,cleanscrape/tennisexplorer-scraper,cleanscrape/espn-sports-scores-injury-reports"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-sports": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/tennis-match-data,cleanscrape/tennis-rankings-scraper,cleanscrape/tennisexplorer-scraper,cleanscrape/espn-sports-scores-injury-reports"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Flashscore Tennis Scraper for Tennis Matches and Stats](https://apify.com/cleanscrape/tennis-match-data) | `cleanscrape/tennis-match-data` | Tennis match data from Flashscore. |
| [ATP and WTA Tennis Rankings Scraper](https://apify.com/cleanscrape/tennis-rankings-scraper) | `cleanscrape/tennis-rankings-scraper` | Current ATP and WTA tennis rankings from Flashscore: singles, doubles, the race to the finals and doubles team races. |
| [TennisExplorer Match Results and Betting Odds Scraper](https://apify.com/cleanscrape/tennisexplorer-scraper) | `cleanscrape/tennisexplorer-scraper` | TennisExplorer scraper for tennis match results and betting odds: every ATP, WTA, Challenger and ITF singles match by date, tournament or player, with score, round, surface and average odds, plus each bookmaker's opening and closing odds. |
| [ESPN Sports Scores and Injury Reports Scraper](https://apify.com/cleanscrape/espn-sports-scores-injury-reports) | `cleanscrape/espn-sports-scores-injury-reports` | Sports scores, schedules and results from ESPN for the NFL, NBA, MLB, NHL, WNBA, college sports and top soccer leagues, plus the NFL, NBA, MLB, NHL and WNBA injury reports with status, injury and expected return. |

## Try asking

- Get today's ATP and WTA matches with the bookmakers' odds.
- Show the current WTA top 50 and who moved the most this week.
- List NBA injury reports for tonight's games.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
