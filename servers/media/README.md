# CleanScrape Media Tools

Transcribe audio and video, OCR images and PDFs, extract video frames and download files. A remote MCP server: Apify's hosted MCP server loaded with 5 CleanScrape Actors as tools. No install.

## Connect

Server URL (Streamable HTTP):

```
https://mcp.apify.com/?tools=cleanscrape/audio-video-transcription-whisper,cleanscrape/podcast-transcription,cleanscrape/image-pdf-ocr-text-extractor,cleanscrape/video-frame-extractor,cleanscrape/bulk-file-downloader
```

- **Claude, ChatGPT, Cursor, VS Code and other clients with OAuth:** add the URL as a remote MCP server and sign in to Apify when asked.
- **Clients without OAuth:** send the header `Authorization: Bearer <your Apify API token>` ([create a token](https://console.apify.com/settings/integrations)).

Claude Code:

```
claude mcp add --transport http cleanscrape-media "https://mcp.apify.com/?tools=cleanscrape/audio-video-transcription-whisper,cleanscrape/podcast-transcription,cleanscrape/image-pdf-ocr-text-extractor,cleanscrape/video-frame-extractor,cleanscrape/bulk-file-downloader"
```

JSON config (Cursor, Claude Desktop and others):

```json
{
  "mcpServers": {
    "cleanscrape-media": {
      "url": "https://mcp.apify.com/?tools=cleanscrape/audio-video-transcription-whisper,cleanscrape/podcast-transcription,cleanscrape/image-pdf-ocr-text-extractor,cleanscrape/video-frame-extractor,cleanscrape/bulk-file-downloader"
    }
  }
}
```

## Tools

| Actor | Actor ID | What it returns |
| --- | --- | --- |
| [Audio & Video Transcription (Whisper) for Text and Subtitles](https://apify.com/cleanscrape/audio-video-transcription-whisper) | `cleanscrape/audio-video-transcription-whisper` | Audio and video transcription with Whisper: turn MP3, WAV, M4A, MP4 and MOV files, or another Actor's dataset, into text with timestamps and SRT and VTT subtitles. |
| [Audio Transcription and Speech to Text for Podcasts](https://apify.com/cleanscrape/podcast-transcription) | `cleanscrape/podcast-transcription` | Turn podcast RSS feeds, Apple Podcasts links and audio or video files into text with timestamps. |
| [Image to Text OCR and Scanned PDF Text Extractor](https://apify.com/cleanscrape/image-pdf-ocr-text-extractor) | `cleanscrape/image-pdf-ocr-text-extractor` | Image to text OCR and PDF text extractor: read scanned PDFs, photos, screenshots and receipts in about 80 languages with PP-OCRv6, from links or another Actor's dataset. |
| [Video Frame Extractor for Scene Changes and Thumbnails](https://apify.com/cleanscrape/video-frame-extractor) | `cleanscrape/video-frame-extractor` | Turn video links into still images: one per scene change, every N seconds, a set number of frames or exact timestamps. |
| [Bulk File Downloader for Images, PDFs, Video and Audio](https://apify.com/cleanscrape/bulk-file-downloader) | `cleanscrape/bulk-file-downloader` | Bulk file downloader: download images, PDFs, video and audio from a list of links or from any scraper's results. |

## Try asking

- Transcribe the latest 3 episodes of a podcast RSS feed with timestamps.
- Read the text in these scanned PDF invoices.
- Take one frame per scene from this video link.

## Cost

The tools are Apify Actors billed per result to your Apify account; each Store page lists the price. Apify's free plan includes monthly credit, enough for small runs. The agent shows each run before it starts.

## About

Built and maintained by [CleanScrape](https://apify.com/cleanscrape). The MCP server itself is [Apify's](https://github.com/apify/apify-mcp-server); this listing selects the CleanScrape Actors for this topic. Independent tools, not affiliated with the sites they read. Public data only, no logins.
