# CleanScrape Social Media Data

Public Threads, Pinterest, Telegram, Bilibili, Likee, Kick and Twitch data. A remote MCP server: Apify's hosted MCP server loaded with 8 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/threads-scraper,cleanscrape/pinterest-scraper,cleanscrape/telegram-channel-search-scraper,cleanscrape/telegram-channel-messages-scraper,cleanscrape/bilibili-scraper,cleanscrape/likee-scraper,cleanscrape/kick-sponsor-tracker,cleanscrape/twitch-clips-scraper
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-social "https://mcp.apify.com/?tools=cleanscrape/threads-scraper,cleanscrape/pinterest-scraper,cleanscrape/telegram-channel-search-scraper,cleanscrape/telegram-channel-messages-scraper,cleanscrape/bilibili-scraper,cleanscrape/likee-scraper,cleanscrape/kick-sponsor-tracker,cleanscrape/twitch-clips-scraper"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-social": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/threads-scraper,cleanscrape/pinterest-scraper,cleanscrape/telegram-channel-search-scraper,cleanscrape/telegram-channel-messages-scraper,cleanscrape/bilibili-scraper,cleanscrape/likee-scraper,cleanscrape/kick-sponsor-tracker,cleanscrape/twitch-clips-scraper"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Meta Threads Scraper for Posts and Replies](https://apify.com/cleanscrape/threads-scraper) | `cleanscrape/threads-scraper` | Collect public Threads posts from accounts, and Threads replies from post links. |
| [Pinterest Scraper API for Pins and Pinterest Keyword Search](https://apify.com/cleanscrape/pinterest-scraper) | `cleanscrape/pinterest-scraper` | Collect public Pinterest pins with image/video links, source websites and available save counts. |
| [Telegram Channel Search and Telegram Group Search Scraper](https://apify.com/cleanscrape/telegram-channel-search-scraper) | `cleanscrape/telegram-channel-search-scraper` | Telegram channel search and Telegram group search by topic or keyword: a Telegram channel finder returning each public channel or group with link, exact subscribers, description, latest post date and verified mark. |
| [Telegram Channel Messages Scraper with Comments](https://apify.com/cleanscrape/telegram-channel-messages-scraper) | `cleanscrape/telegram-channel-messages-scraper` | Export public Telegram channel messages: text, date, views, reactions, media and links, with optional comments and exact subscriber counts. |
| [Bilibili Scraper for Videos, Comments, Danmaku, Creators](https://apify.com/cleanscrape/bilibili-scraper) | `cleanscrape/bilibili-scraper` | Scrape Bilibili videos (B站) with views, likes, coins, favorites and tags, plus danmaku (弹幕) with their time in the video, top comments and replies, and UP主 creator profiles. |
| [Likee Scraper API](https://apify.com/cleanscrape/likee-scraper) | `cleanscrape/likee-scraper` | Export Likee posts or read the comments behind the counts. |
| [Kick Sponsor Tracker for Streamers, Brands and Promo Codes](https://apify.com/cleanscrape/kick-sponsor-tracker) | `cleanscrape/kick-sponsor-tracker` | Find which brands Kick streamers promote: casinos, skin sites, game stores and more, from !commands in live titles, the last month of broadcasts, channel links and promo codes. |
| [Twitch Clips Scraper with MP4 Download Links](https://apify.com/cleanscrape/twitch-clips-scraper) | `cleanscrape/twitch-clips-scraper` | Twitch clips scraper: the top clips of any channel or category (day, week, month, all time) or clips by link, with views, duration, date, game, clipper, the source VOD moment and signed MP4 download links. |

## Try asking

- Find public Telegram channels about AI startups and their subscriber counts.
- Collect the last 100 Threads posts of an account with likes and replies.
- Which brands do the top Kick streamers promote?
- Get the most viewed Twitch clips of a channel this week with MP4 download links.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
