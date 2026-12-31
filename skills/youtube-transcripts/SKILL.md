---
name: youtube-transcripts
description: "Get the transcript (captions, subtitles) of YouTube videos, Shorts, channels, playlists and searches: full text, timed segments, language, auto-generated flag, title, channel, views, date. Any language, optional translation. No login, no API key. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/youtube-transcripts. Use for tasks like: Transcripts of a YouTube channel's latest videos; Transcripts of the top YouTube videos for a search."
---

# YouTube Transcript Scraper

Get the transcript (captions, subtitles) of YouTube videos, Shorts, channels, playlists and searches: full text, timed segments, language, auto-generated flag, title, channel, views, date. Any language, optional translation. No login, no API key. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/youtube-transcripts`](https://apify.com/carabain-digital/youtube-transcripts?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,000 transcripts with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~youtube-transcripts/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~youtube-transcripts/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"startUrls": ["https://www.youtube.com/@TED/videos"], "maxVideos": 10, "language": "en", "includeTimestamps": true}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/youtube-transcripts").call(run_input={'startUrls': ['https://www.youtube.com/@TED/videos'], 'maxVideos': 10, 'language': 'en', 'includeTimestamps': True})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/youtube-transcripts`.

## Input

| Field | Type | Description |
|---|---|---|
| `startUrls` | array | YouTube links or video IDs, one per line. Videos: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`, `https://youtu.be/...`, `https://www.youtube.com/shorts/...`, `/embed/...`, `/live/...` or just the 11-character ID. Channels (`https://www.youtube.com/@TED`) and playlists (`https://www.youtube.com/playlist?list=PL...`) give their latest videos, up to Max videos per URL. |
| `searchQueries` | array | Keywords to search on YouTube, one per line. Example: `how to learn python`. The transcripts of the top results are returned, up to Max videos per URL or search. |
| `maxVideos` | integer | How many videos to read for each channel, playlist or search query (single video links are always read). Example: `50`. Default: `10`. |
| `limit` | integer | Cap on the whole run across all inputs. `0` means no cap. Example: `500`. Use it with Maximum cost per run to bound the spend. Default: `0`. |
| `language` | string | Language code of the transcript you want, for example `en`, `es`, `de`, `pt-BR` (`en` also matches `en-GB`). An uploaded track beats the auto-generated one. When a video has no track in this language, you get its own language (see `languageCode` in the output). Leave empty for each video's own language. Default: `"en"`. |
| `translateTo` | string | Language code to machine-translate the transcript into with YouTube's own translation, for example `de`. Only for videos whose captions YouTube lets people translate; other videos are skipped. Translation is slower and YouTube rate-limits it harder. Leave empty for no translation. |
| `includeTimestamps` | boolean | Also return `segments`: a list of `{start, duration, text}` in seconds for every caption line, for subtitles, search-by-time and video chapters. The plain `transcript` text is always included. Default: `false`. |
| `channelTab` | string | Which tab to read for channel URLs that do not name one. A URL that ends in `/shorts` or `/streams` always uses that tab. Newest first. Values: `videos`, `shorts`, `streams`. Default: `"videos"`. |
| `searchSort` | string | How YouTube orders search results. `Relevance` is YouTube's own ranking. Values: `relevance`, `viewCount`, `rating`. Default: `"relevance"`. |
| `searchUploadDate` | string | Only search results uploaded within this period. Values: `any`, `hour`, `today`, `week`, `month`, `year`. Default: `"any"`. |
| `searchType` | string | `All` includes the Shorts that YouTube mixes into search results. `Videos only` leaves them out. Values: `all`, `videos`. Default: `"all"`. |

## Examples

**Transcripts of a YouTube channel's latest videos**: The English transcripts of the 10 newest videos of a YouTube channel (TED here) with timed segments, title, views and date. Replace the URL with any channel or playlist. Export to JSON, CSV or Excel.

```json
{
  "startUrls": [
    "https://www.youtube.com/@TED/videos"
  ],
  "maxVideos": 10,
  "language": "en",
  "includeTimestamps": true
}
```

**Transcripts of the top YouTube videos for a search**: The transcripts of the 20 top YouTube results for a keyword, for research, summaries and AI datasets. Replace the query with any keyword. Export to JSON, CSV or Excel.

```json
{
  "searchQueries": [
    "how to learn python"
  ],
  "maxVideos": 20,
  "language": "en",
  "searchType": "videos"
}
```

## Output

One dataset item per result. Main fields: `title`, `channelName`, `languageCode`, `isAutoGenerated`, `wordCount`, `durationSeconds`, `viewCount`, `publishDate`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `youtube:<video id>` |
| `videoId` | string | YouTube video ID |
| `url` | string | Video URL |
| `title` | string | Video title |
| `channelName` | string | Channel name |
| `channelId` | string | Channel ID |
| `channelUrl` | string | Channel URL |
| `languageCode` | string | Language of the transcript (YouTube code) |
| `languageName` | string | Language name as YouTube shows it |
| `isAutoGenerated` | boolean | The captions were generated by YouTube's speech recognition (no uploaded track) |
| `isTranslated` | boolean | The transcript is YouTube's machine translation (Translate to) |
| `availableLanguages` | array | Every caption track of the video: language code, name, auto-generated flag |
| `transcript` | string | The whole transcript as plain text |
| `wordCount` | integer | Words in the transcript |
| `segmentCount` | integer | Caption segments in the transcript |
| `segments` | array | Timed caption segments `{start, duration, text}` in seconds (only with Timestamps) |
| `durationSeconds` | integer | Video length in seconds |
| `viewCount` | integer | View count |
| `publishDate` | string | Upload date, YYYY-MM-DD (null when YouTube does not show it) |
| `isLive` | boolean | The video is or was a live stream |
| `source` | string | Where the video came from: `video`, `search`, `channel` or `playlist` |
| `input` | string | The search query or URL this video came from |
| `scrapedAt` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $1.00 per 1,000 transcripts on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [YouTube Transcript Scraper](https://apify.com/carabain-digital/youtube-transcripts?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [YouTube Transcript Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/youtube-transcripts/)
