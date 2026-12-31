---
name: youtube-comments
description: "Scrape the comments of any YouTube video or Short: text, author, likes, reply count, date, pinned and creator-hearted flags, plus replies. Top or newest first. No login, no API key. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/youtube-comments. Use for tasks like: Top 100 comments of a YouTube video; Newest YouTube comments with replies."
---

# YouTube Comments Scraper

Scrape the comments of any YouTube video or Short: text, author, likes, reply count, date, pinned and creator-hearted flags, plus replies. Top or newest first. No login, no API key. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/youtube-comments`](https://apify.com/carabain-digital/youtube-comments?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 22,727 comments with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~youtube-comments/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~youtube-comments/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"urls": ["https://www.youtube.com/watch?v=dQw4w9WgXcQ"], "maxComments": 100, "sort": "top"}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/youtube-comments").call(run_input={'urls': ['https://www.youtube.com/watch?v=dQw4w9WgXcQ'], 'maxComments': 100, 'sort': 'top'})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/youtube-comments`.

## Input

| Field | Type | Description |
|---|---|---|
| `urls` | array | YouTube videos and Shorts, one URL per line. Examples: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`, `https://youtu.be/dQw4w9WgXcQ`, `https://www.youtube.com/shorts/41UzbuW6wJs`. A bare video ID works too. Up to 1,000 per run. Videos with comments turned off or that are private or removed are skipped with a message in the log. |
| `maxComments` | integer | Stop after this many rows per video (replies count too when you switch them on). Example: `500`. `Top` ends around 1,200 comments per video where YouTube stops paging; `newest` goes much deeper. Default: `100`. |
| `sort` | string | `top` is YouTube's default ranking (pinned and most liked first). `newest` lists the latest comments first, handy for monitoring a video: run it on a schedule. Values: `top`, `newest`. Default: `"top"`. |
| `includeReplies` | boolean | Also scrape the replies under each comment, as their own rows right after the comment (`isReply` true, `parentCommentId` set). Replies count towards the max comments and are billed like comments. Default: `false`. |
| `maxRepliesPerComment` | integer | Only used with Include replies. Caps the replies taken from one comment, so a single viral comment with 700 replies cannot use up the whole limit. Example: `50`. Default: `10`. |

## Examples

**Top 100 comments of a YouTube video**: The 100 top comments of a YouTube video with text, author, likes, reply count, date and whether the creator pinned or hearted them. Replace the URL with any video or Short. Export to JSON, CSV or Excel.

```json
{
  "urls": [
    "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
  ],
  "maxComments": 100,
  "sort": "top"
}
```

**Newest YouTube comments with replies**: The 200 newest comments of two YouTube videos, each with up to 5 replies, for brand and community monitoring. Run it on a schedule to catch new comments. Replace the URLs with your own videos. Export to JSON, CSV or Excel.

```json
{
  "urls": [
    "https://www.youtube.com/watch?v=jNQXAC9IVRw",
    "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
  ],
  "maxComments": 200,
  "sort": "newest",
  "includeReplies": true,
  "maxRepliesPerComment": 5
}
```

## Output

One dataset item per result. Main fields: `author`, `text`, `likeCount`, `replyCount`, `publishedTimeText`, `isReply`, `videoTitle`, `videoUrl`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `youtube:<comment id>` |
| `videoId` | string | YouTube video ID |
| `videoUrl` | string | URL of the video |
| `videoTitle` | string | Title of the video |
| `commentId` | string | Comment ID; a reply's ID is `<parent id>.<suffix>` |
| `text` | string | The comment text |
| `author` | string | Display name of the commenter (usually `@handle`) |
| `authorHandle` | string | Channel handle with the @, when the channel has one |
| `authorChannelId` | string | Channel ID of the commenter |
| `authorUrl` | string | Channel URL of the commenter |
| `authorAvatar` | string | Profile picture URL (88 px) |
| `authorIsVerified` | boolean | The commenter's channel is verified |
| `authorIsCreator` | boolean | The commenter is the channel that uploaded the video |
| `isPinned` | boolean | The comment is pinned by the creator |
| `isHeartedByCreator` | boolean | The creator gave the comment a heart |
| `likeCount` | integer | Likes. YouTube shows rounded counts above 1,000 (`74K` becomes 74000), not exact ones |
| `replyCount` | integer | Number of replies (0 for a reply) |
| `publishedTimeText` | string | When it was posted, as YouTube shows it (`7 years ago`, `3 weeks ago (edited)`) |
| `publishedAt` | string | Approximate posting time (UTC ISO 8601) computed from `publishedTimeText`; as coarse as that text (a day for `1 day ago`, a year for `7 years ago`) |
| `isReply` | boolean | True for a reply to another comment |
| `parentCommentId` | string | `commentId` of the comment a reply answers; null for top-level comments |
| `scrapedAt` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.22 per 1,000 comments on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [YouTube Comments Scraper](https://apify.com/carabain-digital/youtube-comments?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [YouTube Comments Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/youtube-comments/)
