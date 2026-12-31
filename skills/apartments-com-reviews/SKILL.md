---
name: apartments-com-reviews
description: "Scrape all reviews of any apartment community on Apartments.com: rating (1-5), text, date, reviewer and reply. Export to JSON, CSV or Excel. Runs the Apify Actor carabain-digital/apartments-com-reviews. Use for tasks like: Export Apartments.com reviews to CSV or Excel; Monitor new Apartments.com reviews of your apartment community."
---

# Apartments.com Reviews Scraper

Scrape all reviews of any apartment community on Apartments.com: rating (1-5), text, date, reviewer and reply. Export to JSON, CSV or Excel.

Runs on Apify as the Actor [`carabain-digital/apartments-com-reviews`](https://apify.com/carabain-digital/apartments-com-reviews?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 1,666 reviews with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~apartments-com-reviews/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~apartments-com-reviews/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"url": "https://www.apartments.com/the-lodge-at-spring-shadows-houston-tx/v4276zd/", "limit": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/apartments-com-reviews").call(run_input={'url': 'https://www.apartments.com/the-lodge-at-spring-shadows-houston-tx/v4276zd/', 'limit': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/apartments-com-reviews`.

## Input

| Field | Type | Description |
|---|---|---|
| `url` | string | The property page, e.g. https://www.apartments.com/the-lodge-at-spring-shadows-houston-tx/v4276zd/ |
| `limit` | integer | Stop after this many reviews (newest first). Leave empty for all. |
| `cutoff_date` | string | Skip reviews published before this date (YYYY-MM-DD). Useful for incremental runs. |
| `aiAnalysis` | boolean | Adds sentiment (positive, neutral, negative or mixed), a score from -1 to 1, up to 5 topics and a one-line summary to each review with text, using AI. Charged as the AI review analysis add-on per analysed review; reviews without text are not charged. Default: `false`. |

## Examples

**Export Apartments.com reviews to CSV or Excel**: Download the newest 100 reviews of an apartment community on Apartments.com: star rating, review text, date, reviewer name and the apartment community's reply. Replace the example URL with any apartment community's Apartments.com page and export the result to CSV, Excel or JSON.

```json
{
  "url": "https://www.apartments.com/the-lodge-at-spring-shadows-houston-tx/v4276zd/",
  "limit": 100
}
```

**Monitor new Apartments.com reviews of your apartment community**: Fetch the 20 newest reviews of an apartment community on Apartments.com. Schedule this task daily or weekly to track new ratings and replies, send them to Google Sheets, Slack or your own app, and pay only for the reviews you fetch.

```json
{
  "url": "https://www.apartments.com/the-lodge-at-spring-shadows-houston-tx/v4276zd/",
  "limit": 20
}
```

## Output

One dataset item per result. Main fields: `published_at`, `rating`, `author`, `title`, `text`, `reply`, `source_url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Apartments.com review ID, stable across runs |
| `author` | string | Reviewer name as shown on Apartments.com |
| `rating` | integer | Rating as 1-5 stars |
| `title` | string | Review title, if the site has one |
| `text` | string | Review text |
| `published_at` | string | Publication date, ISO 8601 UTC |
| `reply` | string | The apartment community's public reply |
| `replied_at` | string | Reply date, ISO 8601 UTC, if published |
| `source_url` | string | The Apartments.com URL that was scraped |

## Price

Pay per result: $3.00 per 1,000 reviews on the Apify Free plan, less on paid plans, plus $0.025 per run start per GB of memory ($0.10 on the Free plan). No subscription; Apify bills the run to the user's account.
- AI review analysis: $3.00 per 1,000. Sentiment, a score from -1 to 1, topics and a one-line summary for each review with text.

Store page, reviews and full documentation: [Apartments.com Reviews Scraper](https://apify.com/carabain-digital/apartments-com-reviews?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Apartments.com Reviews Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/apartments-com-reviews/)
