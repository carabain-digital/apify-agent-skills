---
name: video-transcripts
description: "Turn TikTok videos and Instagram Reels into text. Uses TikTok's own captions when a video has them (free) and AI speech-to-text otherwise, any language, optional timestamps. Plus author, caption, date, views, likes and comments. No login. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/video-transcripts. Use for tasks like: Transcripts of TikTok news videos; Instagram Reel transcripts with timestamps."
---

# TikTok & Instagram Reels Transcript Scraper

Turn TikTok videos and Instagram Reels into text. Uses TikTok's own captions when a video has them (free) and AI speech-to-text otherwise, any language, optional timestamps. Plus author, caption, date, views, likes and comments. No login. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/video-transcripts`](https://apify.com/carabain-digital/video-transcripts?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 1,010 videos with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~video-transcripts/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~video-transcripts/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"urls": ["https://www.tiktok.com/@cnn/video/7704296302703611149", "https://www.tiktok.com/@theeconomist/video/7571522371102723350"]}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/video-transcripts").call(run_input={'urls': ['https://www.tiktok.com/@cnn/video/7704296302703611149', 'https://www.tiktok.com/@theeconomist/video/7571522371102723350']})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/video-transcripts`.

## Input

| Field | Type | Description |
|---|---|---|
| `urls` | array | TikTok videos and Instagram Reels, one URL per line. Examples: `https://www.tiktok.com/@cnn/video/7704296302703611149`, `https://vm.tiktok.com/ZMabc123/`, `https://www.instagram.com/reel/C8CaBfWs1mr/`, `https://www.instagram.com/p/C8CaBfWs1mr/`. Public videos only. Up to 1,000 per run. |
| `aiTranscription` | boolean | Transcribes the audio with AI (OpenAI speech-to-text) when the video has no captions: all Instagram Reels and TikToks without TikTok's own captions. Charged per started minute of audio, only for videos the AI transcribed. Switch off to get captions only (free TikTok captions; Instagram rows then have no transcript). Default: `true`. |
| `useCaptions` | boolean | Most TikToks with speech carry TikTok's automatic captions. Using them is free and keeps the timestamps. Switch off to have the AI transcribe every video instead (charged per minute). Default: `true`. |
| `language` | string | Two-letter language code of the speech, e.g. `en`, `es`, `nl`. Picks the TikTok caption in that language and tells the AI which language to expect, which helps with short clips and songs. Leave empty to detect it. |
| `includeTimestamps` | boolean | Adds `segments`: the transcript split into lines with start and end in seconds, for subtitles or quotes. Free from TikTok captions; from the AI it needs a model that costs twice as much, so each AI minute counts twice. Default: `false`. |
| `maxDurationMinutes` | integer | Videos longer than this are not sent to the AI, so one long video cannot run up the cost. Example: `10`. They still get a row with their captions (if any) and metadata. Default: `30`. |

## Examples

**Transcripts of TikTok news videos**: The spoken text of CNN and The Economist TikToks, from TikTok's own captions, with author, caption, publish date, views and likes. Replace the URLs with any TikTok videos. Export to JSON, CSV or Excel.

```json
{
  "urls": [
    "https://www.tiktok.com/@cnn/video/7704296302703611149",
    "https://www.tiktok.com/@theeconomist/video/7571522371102723350"
  ]
}
```

**Instagram Reel transcripts with timestamps**: AI transcript of an Instagram Reel, split into timed segments for subtitles or quotes, plus author, caption, date and likes. Replace the URL with any public Reel. Export to JSON, CSV or Excel.

```json
{
  "urls": [
    "https://www.instagram.com/reel/C8CaBfWs1mr/"
  ],
  "includeTimestamps": true
}
```

## Output

One dataset item per result. Main fields: `author`, `platform`, `published_at`, `duration_seconds`, `transcript_source`, `transcript`, `likes`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `tiktok:<video id>` or `instagram:<shortcode>` |
| `platform` | string | `tiktok` or `instagram` |
| `url` | string | Canonical URL of the video |
| `video_id` | string | TikTok video id or Instagram shortcode |
| `author` | string | Username of the creator, without @ |
| `author_name` | string | Display name of the creator |
| `caption` | string | The post's own caption (description) with hashtags |
| `published_at` | string | When the video was posted, UTC ISO 8601 |
| `duration_seconds` | number | Length of the video in seconds |
| `views` | integer | Play count (TikTok; Instagram does not show it to logged-out visitors: null) |
| `likes` | integer | Like count |
| `comments` | integer | Comment count |
| `shares` | integer | Share count (TikTok only) |
| `language` | string | Language of the transcript, ISO 639-1 (null when the AI did not report it) |
| `transcript` | string | The spoken text. Null when the video has no speech, no captions and AI transcription was off or skipped |
| `segments` | array | With `includeTimestamps`: the transcript as `{start, end, text}` lines, times in seconds; AI segments also carry `speaker` (A, B, ...) |
| `transcript_source` | string | `captions` (TikTok's own captions, free), `ai` (AI transcription add-on) or `none` |
| `ai_minutes` | integer | Started minutes of audio charged for the AI transcription add-on; 0 for captions |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $4.95 per 1,000 videos on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- AI transcription: $6.00 per 1,000. Charged per started minute of audio the AI transcribed (videos without captions). A 45-second Reel is one minute; with timestamps a minute counts twice.

Store page, reviews and full documentation: [TikTok & Instagram Reels Transcript Scraper](https://apify.com/carabain-digital/video-transcripts?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [TikTok & Instagram Reels Transcript Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/video-transcripts/)
