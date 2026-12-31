---
name: healthcare-reviews
description: "Scrape doctor reviews from Zocdoc, Healthgrades, Vitals and WebMD in one run. Paste your links in any mix: each one is detected and scraped. One dataset with rating (1-5), text, date, reply and source. Runs the Apify Actor carabain-digital/healthcare-reviews. Use for tasks like: Compare doctor reviews on Zocdoc, Healthgrades, Vitals, WebMD; Export Healthgrades, Vitals and WebMD reviews to CSV or Excel."
---

# Healthcare Reviews Scraper

Scrape doctor reviews from Zocdoc, Healthgrades, Vitals and WebMD in one run. Paste your links in any mix: each one is detected and scraped. One dataset with rating (1-5), text, date, reply and source.

Runs on Apify as the Actor [`carabain-digital/healthcare-reviews`](https://apify.com/carabain-digital/healthcare-reviews?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 2,976 reviews with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~healthcare-reviews/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~healthcare-reviews/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"startUrls": [{"url": "https://www.zocdoc.com/practice/westside-family-medicine-1174"}, {"url": "https://www.healthgrades.com/physician/dr-jonathon-wertz-x5ksw"}, {"url": "https://www.vitals.com/doctors/beth-shubin-stein-epgjil"}, {"url": "https://doctor.webmd.com/doctor/anne-allen-39dc0b60-ef7b-47d0-9893-e7ac395a44db-overview"}], "limit": 50}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/healthcare-reviews").call(run_input={'startUrls': [{'url': 'https://www.zocdoc.com/practice/westside-family-medicine-1174'}, {'url': 'https://www.healthgrades.com/physician/dr-jonathon-wertz-x5ksw'}, {'url': 'https://www.vitals.com/doctors/beth-shubin-stein-epgjil'}, {'url': 'https://doctor.webmd.com/doctor/anne-allen-39dc0b60-ef7b-47d0-9893-e7ac395a44db-overview'}], 'limit': 50})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/healthcare-reviews`.

## Input

| Field | Type | Description |
|---|---|---|
| `startUrls` | array | Links to the doctor or practice pages whose reviews you want. Mix sites and add several links per site: the site of each link is detected automatically. Supported: Zocdoc, Healthgrades, Vitals and WebMD (doctor.webmd.com). Links from other sites are skipped with a message in the log. Format: `[{"url": "https://..."}]`. |
| `limit` | integer | Stop after this many reviews for each link (newest first). Ten links with 100 means up to 1,000 reviews. Default: `100`. |
| `cutoff_date` | string | Skip reviews published before this date (YYYY-MM-DD). Useful for incremental runs. |
| `aiAnalysis` | boolean | Adds sentiment (positive, neutral, negative or mixed), a score from -1 to 1, up to 5 topics and a one-line summary to each review with text, using AI. Charged as the AI review analysis add-on per analysed review; reviews without text are not charged. Default: `false`. |

## Examples

**Compare doctor reviews on Zocdoc, Healthgrades, Vitals, WebMD**: Fetch the 50 newest reviews per link from Zocdoc, Healthgrades, Vitals and WebMD into a single dataset with a source column. Replace the example links with your doctor's or practice's pages on each site to compare ratings, reviews and replies across platforms, then export to CSV, Excel or JSON.

```json
{
  "startUrls": [
    {
      "url": "https://www.zocdoc.com/practice/westside-family-medicine-1174"
    },
    {
      "url": "https://www.healthgrades.com/physician/dr-jonathon-wertz-x5ksw"
    },
    {
      "url": "https://www.vitals.com/doctors/beth-shubin-stein-epgjil"
    },
    {
      "url": "https://doctor.webmd.com/doctor/anne-allen-39dc0b60-ef7b-47d0-9893-e7ac395a44db-overview"
    }
  ],
  "limit": 50
}
```

**Export Healthgrades, Vitals and WebMD reviews to CSV or Excel**: Download the 50 newest patient reviews per link from Healthgrades, Vitals and WebMD in one dataset: star rating, review text, date, reviewer and the site each review came from. Replace the example links with your own, schedule it weekly to monitor new reviews and export to CSV, Excel or JSON.

```json
{
  "startUrls": [
    {
      "url": "https://www.healthgrades.com/physician/dr-jonathon-wertz-x5ksw"
    },
    {
      "url": "https://www.vitals.com/doctors/beth-shubin-stein-epgjil"
    },
    {
      "url": "https://doctor.webmd.com/doctor/anne-allen-39dc0b60-ef7b-47d0-9893-e7ac395a44db-overview"
    }
  ],
  "limit": 50
}
```

## Output

One dataset item per result. Main fields: `source`, `published_at`, `rating`, `author`, `title`, `text`, `reply`, `source_url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Review ID prefixed with the site, e.g. vitals:abc123; unique across sites and stable across runs |
| `source` | string | Site the review comes from: zocdoc, healthgrades, vitals or webmd |
| `author` | string | Reviewer name as shown on the site |
| `rating` | integer | Rating as 1-5 stars |
| `title` | string | Review title, if the site has one |
| `text` | string | Review text |
| `published_at` | string | Publication date, ISO 8601 UTC |
| `reply` | string | The doctor's or practice's public reply |
| `replied_at` | string | Reply date, ISO 8601 UTC, if published |
| `source_url` | string | The link from your input that this review was scraped from |

## Price

Pay per result: from $1.68 per 1,000 reviews on the Apify Free plan, less on paid plans, plus $0.025 per run start per GB of memory ($0.10 on the Free plan). No subscription; Apify bills the run to the user's account.
- Zocdoc review: $5.70 per 1,000.
- Healthgrades review: $1.68 per 1,000.
- Vitals review: $2.28 per 1,000.
- WebMD review: $2.40 per 1,000.
- AI review analysis: $3.00 per 1,000. Sentiment, a score from -1 to 1, topics and a one-line summary for each review with text.

Store page, reviews and full documentation: [Healthcare Reviews Scraper](https://apify.com/carabain-digital/healthcare-reviews?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Healthcare Reviews Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/healthcare-reviews/)
