---
name: hotels-com-reviews
description: "Scrape all reviews of any hotel on Hotels.com: rating (1-5), text, date, reviewer and reply. Export to JSON, CSV or Excel. Runs the Apify Actor carabain-digital/hotels-com-reviews. Use for tasks like: Export Hotels.com reviews to CSV or Excel; Monitor new Hotels.com reviews of your hotel."
---

# Hotels.com Reviews Scraper

Scrape all reviews of any hotel on Hotels.com: rating (1-5), text, date, reviewer and reply. Export to JSON, CSV or Excel.

Runs on Apify as the Actor [`carabain-digital/hotels-com-reviews`](https://apify.com/carabain-digital/hotels-com-reviews?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 2,083 reviews with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~hotels-com-reviews/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~hotels-com-reviews/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"url": "https://www.hotels.com/ho116628/the-lodge-hotel-putney-london-united-kingdom/", "limit": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/hotels-com-reviews").call(run_input={'url': 'https://www.hotels.com/ho116628/the-lodge-hotel-putney-london-united-kingdom/', 'limit': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/hotels-com-reviews`.

## Input

| Field | Type | Description |
|---|---|---|
| `url` | string | The hotel page (/ho<id>/...), e.g. https://www.hotels.com/ho116628/the-lodge-hotel-putney-london-united-kingdom/ |
| `limit` | integer | Stop after this many reviews (newest first). Leave empty for all. |
| `cutoff_date` | string | Skip reviews published before this date (YYYY-MM-DD). Useful for incremental runs. |
| `aiAnalysis` | boolean | Adds sentiment (positive, neutral, negative or mixed), a score from -1 to 1, up to 5 topics and a one-line summary to each review with text, using AI. Charged as the AI review analysis add-on per analysed review; reviews without text are not charged. Default: `false`. |

## Examples

**Export Hotels.com reviews to CSV or Excel**: Download the newest 100 reviews of a hotel on Hotels.com: star rating, review text, date, reviewer name and the hotel's reply. Replace the example URL with any hotel's Hotels.com page and export the result to CSV, Excel or JSON.

```json
{
  "url": "https://www.hotels.com/ho116628/the-lodge-hotel-putney-london-united-kingdom/",
  "limit": 100
}
```

**Monitor new Hotels.com reviews of your hotel**: Fetch the 20 newest reviews of a hotel on Hotels.com. Schedule this task daily or weekly to track new ratings and replies, send them to Google Sheets, Slack or your own app, and pay only for the reviews you fetch.

```json
{
  "url": "https://www.hotels.com/ho116628/the-lodge-hotel-putney-london-united-kingdom/",
  "limit": 20
}
```

## Output

One dataset item per result. Main fields: `published_at`, `rating`, `author`, `title`, `text`, `reply`, `source_url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Hotels.com review ID, stable across runs |
| `author` | string | Reviewer name as shown on Hotels.com |
| `rating` | integer | Rating as 1-5 stars |
| `title` | string | Review title, if the site has one |
| `text` | string | Review text |
| `published_at` | string | Publication date, ISO 8601 UTC |
| `reply` | string | The hotel's public reply |
| `replied_at` | string | Reply date, ISO 8601 UTC, if published |
| `source_url` | string | The Hotels.com URL that was scraped |

## Price

Pay per result: $2.40 per 1,000 reviews on the Apify Free plan, less on paid plans, plus $0.0375 per run start per GB of memory ($0.15 on the Free plan). No subscription; Apify bills the run to the user's account.
- AI review analysis: $3.00 per 1,000. Sentiment, a score from -1 to 1, topics and a one-line summary for each review with text.

Store page, reviews and full documentation: [Hotels.com Reviews Scraper](https://apify.com/carabain-digital/hotels-com-reviews?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Hotels.com Reviews Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/hotels-com-reviews/)
