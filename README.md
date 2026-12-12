# CleanScrape MCP servers

Remote MCP servers that give AI agents (Claude, ChatGPT, Cursor, VS Code, n8n and others) live public web data: app and product reviews, app store charts, Google data, jobs, sports, social media, e-commerce, events, plus transcription and OCR tools. Each server is Apify's hosted MCP server loaded with a topic's [CleanScrape](https://apify.com/cleanscrape) Actors as tools. Nothing to install: add the URL and sign in to Apify.

| Server | What it covers | Tools |
| --- | --- | ---: |
| [CleanScrape Review Data](servers/reviews) | App Store, Google Play, Steam, Shopify, AliExpress and Chrome Web Store reviews. | 5 |
| [CleanScrape App Store Data](servers/app-stores) | App Store and Google Play search, top charts by country and app reviews. | 3 |
| [CleanScrape Google Data](servers/google) | Google Trends, Trending Now, News, Shopping, Flights and Hotels data. | 6 |
| [CleanScrape Job Data](servers/jobs) | Jobs from Google Jobs, French job boards and company career sites like Workday and Greenhouse. | 3 |
| [CleanScrape SEO Tools](servers/seo) | Google People Also Ask with AI Overviews, Google Trends and bulk Lighthouse audits. | 3 |
| [CleanScrape Tennis and Sports Data](servers/sports) | Tennis results, match stats, ATP and WTA rankings, betting odds, ESPN scores and injuries. | 4 |
| [CleanScrape Media Tools](servers/media) | Transcribe audio and video, OCR images and PDFs, extract video frames and download files. | 5 |
| [CleanScrape Social Media Data](servers/social) | Public Threads, Pinterest, Telegram, Bilibili, Likee, Kick and Twitch data. | 8 |
| [CleanScrape E-commerce Data](servers/ecommerce) | Google Shopping prices, TikTok Shop products, Whatnot listings and sellers, product reviews. | 6 |
| [CleanScrape Events Data](servers/events) | Luma events by city, trade show exhibitor lists and official economic release dates. | 3 |

## Connect

Open a server's folder for its URL and setup lines. The general shape:

```
https://mcp.apify.com/?tools=cleanscrape/<actor>,cleanscrape/<actor>
```

Clients with OAuth sign you in to Apify. Others send `Authorization: Bearer <your Apify API token>`. You can also make your own mix of any CleanScrape Actors this way.

## Agent skills

For Claude Code, Codex and other skill-aware agents, each Actor also has a skill with research workflows: [CleanScrape/agent-skills](https://github.com/CleanScrape/agent-skills).

## Cost

Each tool is an Apify Actor billed per result to your Apify account (prices on each Store page). Apify's free plan includes monthly credit.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server is [Apify's](https://github.com/apify/apify-mcp-server). The servers are listed in the [MCP Registry](https://registry.modelcontextprotocol.io) under `io.github.CleanScrape/*`. Independent tools, not affiliated with the sites they read.

MIT License.
