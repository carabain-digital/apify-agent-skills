---
name: telegram-channels
description: "Scrape public Telegram channels without login: subscribers, description and every post with text, date, views, reactions, photos, videos, links and forwards. Filter by date range or keyword, page back through the whole channel history. Export JSON, CSV, Excel. Runs the Apify Actor carabain-digital/telegram-channels. Use for tasks like: Latest 100 posts of Telegram's news channels; Telegram channel posts about bots in 2026."
---

# Telegram Channel Scraper: Posts & Subscribers

Scrape public Telegram channels without login: subscribers, description and every post with text, date, views, reactions, photos, videos, links and forwards. Filter by date range or keyword, page back through the whole channel history. Export JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/telegram-channels`](https://apify.com/carabain-digital/telegram-channels?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 7,462 telegram post or channels with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~telegram-channels/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~telegram-channels/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"channels": ["telegram", "durov"], "limit": 100, "max_posts_per_channel": 50}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/telegram-channels").call(run_input={'channels': ['telegram', 'durov'], 'limit': 100, 'max_posts_per_channel': 50})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/telegram-channels`.

## Input

| Field | Type | Description |
|---|---|---|
| `channels` | array | Public Telegram channels, one per line: a username, an @username or a t.me link. Examples: `durov`, `@telegram`, `https://t.me/s/bbcnews`. Only channels with a public web preview work (the ones you can open at t.me/s/<name> without logging in). Up to 500 per run. |
| `limit` | integer | Stop after this many posts over all channels, newest first. Example: `500`. Channel info rows are not counted. Default: `100`. |
| `max_posts_per_channel` | integer | Cap per channel, so one busy channel does not use up the total. Example: `200`. Leave empty for no cap per channel. |
| `from_date` | string | Only posts published on or after this day, YYYY-MM-DD (UTC). Example: `2026-01-01`. The Actor pages back through the channel until it passes this day. |
| `to_date` | string | Only posts published on or before this day, YYYY-MM-DD (UTC). Example: `2026-06-30`. Leave empty for up to today. |
| `keyword` | string | Only posts that match this text, using Telegram's own search inside each channel. Example: `bitcoin`. Separate several words with commas to get posts that match any of them: `bitcoin, ethereum`. Searching across all of Telegram needs a Telegram account and is not offered. |
| `includeChannelInfo` | boolean | Adds one row per channel with title, description, subscribers, photo/video/link counts and verified badge, before its posts. Switch off to get posts only. Default: `true`. |

## Examples

**Latest 100 posts of Telegram's news channels**: The 100 newest posts of the official Telegram News channel and Pavel Durov's channel, with text, date, views, reactions, photos, videos and links, plus subscribers and description for each channel. Export to JSON, CSV or Excel.

```json
{
  "channels": [
    "telegram",
    "durov"
  ],
  "limit": 100,
  "max_posts_per_channel": 50
}
```

**Telegram channel posts about bots in 2026**: Posts of the Telegram News channel published in 2026 that mention bots, found with Telegram's own channel search, with views and links. Change the channel and keyword to monitor any topic. Export to JSON, CSV or Excel.

```json
{
  "channels": [
    "telegram"
  ],
  "keyword": "bot",
  "from_date": "2026-01-01",
  "limit": 200,
  "includeChannelInfo": false
}
```

## Output

One dataset item per result. Main fields: `channel`, `date`, `text`, `views`, `reactions_total`, `media_type`, `url`, `subscribers`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `telegram:<channel>:<post id>` for a post, `telegram:<channel>` for the channel row |
| `type` | string | `post` or `channel`. The channel row (title, subscribers, description) comes first for each channel and has the channel fields filled; post rows have the post fields filled |
| `channel` | string | Channel username without @ |
| `channel_title` | string | Channel name as shown in Telegram |
| `post_id` | integer | Post number inside the channel (the number at the end of t.me/<channel>/<id>) |
| `url` | string | Permalink of the post |
| `date` | string | When the post was published, ISO 8601 with UTC offset |
| `text` | string | Post text with line breaks, no markup (emoji kept). Null for posts with only media |
| `views` | integer | View count (Telegram shows it rounded, e.g. 2.36M becomes 2360000) |
| `reactions_total` | integer | Sum of all reactions on the post, paid stars included; null when none |
| `reactions` | array | Reactions as `{emoji, count}`. `emoji` is `stars` for paid reactions and null for custom emoji, which the preview shows as images only |
| `forwarded_from` | string | Name of the channel or user the post was forwarded from; null for original posts |
| `forwarded_from_url` | string | Link to the original post when the preview gives one |
| `reply_to_post_id` | integer | Post number this post replies to; null if not a reply |
| `edited` | boolean | True when the post was edited after publishing |
| `author` | string | Signature of the author when the channel signs its posts |
| `media_type` | string | `photo`, `video`, `round_video`, `voice`, `document`, `poll`, `sticker` or null for a text-only post |
| `media_urls` | array | Direct URLs of the photos, or of the video (its thumbnail when the video file is not offered). Telegram CDN links expire after a while |
| `video_duration` | string | Length of the video as shown, `m:ss` |
| `document_title` | string | File name of an attached document |
| `poll_question` | string | Question of a poll |
| `link_url` | string | URL of the link preview card under the post |
| `link_site` | string | Site name of the link preview |
| `link_title` | string | Title of the link preview |
| `link_description` | string | Description of the link preview |
| `hashtags` | array | Hashtags in the text, with # |
| `mentions` | array | @usernames mentioned in the text |
| `links` | array | External and t.me URLs linked in the text |
| `description` | string | Channel row: the channel's About text |
| `subscribers` | integer | Channel row: subscriber count (Telegram rounds it, e.g. 9.84M becomes 9840000) |
| `photos_count` | integer | Channel row: number of photos in the channel |
| `videos_count` | integer | Channel row: number of videos in the channel |
| `files_count` | integer | Channel row: number of files in the channel; null if the channel shows none |
| `links_count` | integer | Channel row: number of links in the channel |
| `verified` | boolean | Channel row: verified badge |
| `label` | string | Channel row: `scam` or `fake` when Telegram flags the channel, else null |
| `avatar_url` | string | Channel row: profile picture URL |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.67 per 1,000 telegram post or channels on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Telegram Channel Scraper: Posts & Subscribers](https://apify.com/carabain-digital/telegram-channels?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Telegram Channel Scraper: Posts & Subscribers on data.carabaindigital.com](https://data.carabaindigital.com/actors/telegram-channels/)
