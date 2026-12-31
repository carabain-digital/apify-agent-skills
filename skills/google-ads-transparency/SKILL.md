---
name: google-ads-transparency
description: "Ads from the Google Ads Transparency Center by advertiser, domain, region, format (text, image, video) and date range: advertiser, first and last shown, ad link, plus optional regions and impression ranges per ad. No login. Runs the Apify Actor carabain-digital/google-ads-transparency. Use for tasks like: Competitor ads by domain in the US; Video ads with regions and impressions."
---

# Google Ads Transparency Center Scraper

Ads from the Google Ads Transparency Center by advertiser, domain, region, format (text, image, video) and date range: advertiser, first and last shown, ad link, plus optional regions and impression ranges per ad. No login.

Runs on Apify as the Actor [`carabain-digital/google-ads-transparency`](https://apify.com/carabain-digital/google-ads-transparency?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,882 ads with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~google-ads-transparency/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~google-ads-transparency/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"advertisers": ["nike.com", "adidas.com", "puma.com"], "region": "US", "limit": 200}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/google-ads-transparency").call(run_input={'advertisers': ['nike.com', 'adidas.com', 'puma.com'], 'region': 'US', 'limit': 200})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/google-ads-transparency`.

## Input

| Field | Type | Description |
|---|---|---|
| `advertisers` | array | One per line, mixed is fine. A domain (`nike.com`: every advertiser running ads for that site), an advertiser name (`Spotify`: the best match of Google's search), an advertiser ID (`AR18378488041124659201`) or an Ads Transparency Center advertiser URL. Up to 100. |
| `region` | string | Only ads shown in this country, two-letter code: `US`, `GB`, `DE`, `NL`, `FR`, `BR`, `IN`, `JP`... Type `anywhere` for all regions. Example: `NL`. Default: `"US"`. |
| `format` | string | Only ads of this format. Example: `video`. Values: `any`, `text`, `image`, `video`. Default: `"any"`. |
| `start_date` | string | Only ads that were shown on or after this day, YYYY-MM-DD. Example: `2026-01-01`. Empty = no limit. |
| `end_date` | string | Only ads that were shown on or before this day, YYYY-MM-DD. Example: `2026-06-30`. Empty = no limit. |
| `includeDetails` | boolean | Adds the countries each ad ran in with Google's impression range and first/last day per country, plus the total impression range. One extra request per ad; charged as a separate add-on event per ad. Default: `false`. |
| `limit` | integer | Stop after this many ads in total (across all advertisers). Example: `500`. Leave empty for everything the filters match. Default: `100`. |

## Examples

**Competitor ads by domain in the US**: The latest 200 Google ads in the US for a list of competitor domains (nike.com, adidas.com, puma.com): advertiser, format, first and last day shown and a link to each ad. Swap in your competitors' domains. Export to JSON, CSV or Excel.

```json
{
  "advertisers": [
    "nike.com",
    "adidas.com",
    "puma.com"
  ],
  "region": "US",
  "limit": 200
}
```

**Video ads with regions and impressions**: Video ads of Spotify in any region from 2026 on, with the countries each ad ran in and Google's impression range per country. Handy to see where a brand puts its video budget. Export to JSON, CSV or Excel.

```json
{
  "advertisers": [
    "Spotify"
  ],
  "region": "anywhere",
  "format": "video",
  "start_date": "2026-01-01",
  "includeDetails": true,
  "limit": 100
}
```

## Output

One dataset item per result. Main fields: `advertiser_name`, `domain`, `format`, `first_shown`, `last_shown`, `days_shown`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID, `google-ads:<creative id>` |
| `creative_id` | string | Google's creative ID (CR...) |
| `advertiser_id` | string | Google's advertiser ID (AR...), the one in the Transparency Center URL |
| `advertiser_name` | string | Advertiser name as verified by Google |
| `domain` | string | Domain the ad points to when Google lists one, else null |
| `format` | string | Ad format: `text`, `image` or `video` (as Google classifies the creative) |
| `first_shown` | string | First day Google shows the ad, YYYY-MM-DD |
| `last_shown` | string | Last day the ad was shown, YYYY-MM-DD. Today or yesterday for a running ad |
| `days_shown` | integer | Days between first and last shown, inclusive |
| `image_url` | string | Direct image URL for image ads that expose one, else null |
| `preview_url` | string | Google's ad preview script URL (what the Transparency Center renders the ad from), else null |
| `url` | string | Ad page in the Transparency Center |
| `regions` | array | Only with the Full details add-on: per country the ad ran in, with `region` (ISO code), `impressions_min`, `impressions_max`, `first_shown`, `last_shown`. Null otherwise |
| `impressions_min` | integer | Only with the Full details add-on: lower bound of Google's impression range for the ad in all regions |
| `impressions_max` | integer | Only with the Full details add-on: upper bound of Google's impression range for the ad in all regions |
| `scraped_at` | string | When the run collected the ad, UTC ISO 8601 |

## Price

Pay per result: $0.85 per 1,000 ads on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $1.00 per 1,000. One ad enriched with the countries it ran in, Google's impression range per country and the total impression range.

Store page, reviews and full documentation: [Google Ads Transparency Center Scraper](https://apify.com/carabain-digital/google-ads-transparency?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Google Ads Transparency Center Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/google-ads-transparency/)
