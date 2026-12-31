---
name: facebook-ads-library
description: "Scrape the Meta (Facebook and Instagram) Ad Library by keyword, advertiser page or Ad Library URL: ad text, headline, link, images, videos, carousel cards, start date, status, platforms, page likes, political spend. Any country. No login. Runs the Apify Actor carabain-digital/facebook-ads-library. Use for tasks like: Active ads for a keyword in one country; All ads of a Facebook advertiser page; Political ads with spend and impressions."
---

# Facebook Ads Library Scraper

Scrape the Meta (Facebook and Instagram) Ad Library by keyword, advertiser page or Ad Library URL: ad text, headline, link, images, videos, carousel cards, start date, status, platforms, page likes, political spend. Any country. No login.

Runs on Apify as the Actor [`carabain-digital/facebook-ads-library`](https://apify.com/carabain-digital/facebook-ads-library?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 50,000 ads with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~facebook-ads-library/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~facebook-ads-library/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"queries": ["nike"], "country": "NL", "active_status": "active", "limit": 200}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/facebook-ads-library").call(run_input={'queries': ['nike'], 'country': 'NL', 'active_status': 'active', 'limit': 200})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/facebook-ads-library`.

## Input

| Field | Type | Description |
|---|---|---|
| `queries` | array | One keyword or phrase per line. Matches the ad text, the advertiser name and the link. Example: `nike`, `running shoes`. Combine with the fields below. |
| `pages` | array | Facebook page IDs (`15087023444`) or page URLs (`https://www.facebook.com/nike`): every ad of that page. One per line. |
| `start_urls` | array | Search URLs copied from facebook.com/ads/library after you set filters there (they contain `q=` or `view_all_page_id=`). Their own filters are used; the country, status and type fields below are ignored for them. |
| `country` | string | Only ads that reached people in this country. `ALL` = every country (Meta's `All`). Political and issue ads exist for the countries where Meta publishes them. Example: `NL`. Values: `ALL`, `AE`, `AF`, `AL`, `AM`, `AR`, `AT`, `AU`, `AZ`, `BA`, `BD`, `BE`, `BG`, `BH`, `BO`, `BR`, `BY`, `CA`, `CH`, `CL`, `CN`, `CO`, `CR`, `CY`, `CZ`, `DE`, `DK`, `DO`, `DZ`, `EC`, `EE`, `EG`, `ES`, `FI`, `FR`, `GB`, `GE`, `GH`, `GR`, `GT`, `HK`, `HN`, `HR`, `HU`, `ID`, `IE`, `IL`, `IN`, `IQ`, `IS`, `IT`, `JM`, `JO`, `JP`, `KE`, `KR`, `KW`, `KZ`, `LB`, `LK`, `LT`, `LU`, `LV`, `LY`, `MA`, `MD`, `ME`, `MK`, `MT`, `MX`, `MY`, `NG`, `NI`, `NL`, `NO`, `NP`, `NZ`, `OM`, `PA`, `PE`, `PH`, `PK`, `PL`, `PR`, `PT`, `PY`, `QA`, `RO`, `RS`, `RU`, `SA`, `SE`, `SG`, `SI`, `SK`, `SV`, `TH`, `TN`, `TR`, `TW`, `TZ`, `UA`, `UG`, `US`, `UY`, `UZ`, `VE`, `VN`, `ZA`, `ZW`. Default: `"ALL"`. |
| `active_status` | string | Ads running now, ads that stopped, or both. Values: `active`, `inactive`, `all`. Default: `"active"`. |
| `ad_type` | string | `political_and_issue_ads` adds spend, impressions and the paid-for-by label where Meta publishes them (US, EU...). Values: `all`, `political_and_issue_ads`, `housing`, `employment`, `credit`. Default: `"all"`. |
| `media_type` | string | Only ads with this kind of media. Values: `all`, `image`, `video`, `meme`, `image_and_meme`, `none`. Default: `"all"`. |
| `exact_phrase` | boolean | Match the search term as an exact phrase instead of all its words anywhere. Default: `false`. |
| `limit` | integer | Stop after this many ads in total (across all searches). About 10 ads per second of run time. Example: `500`. Default: `100`. |

## Examples

**Active ads for a keyword in one country**: The 200 newest active Facebook and Instagram ads that mention a keyword (nike) in the Netherlands: advertiser, ad text, headline, landing page, images, start date and platforms. Swap in your own keyword and country. Export to JSON, CSV or Excel.

```json
{
  "queries": [
    "nike"
  ],
  "country": "NL",
  "active_status": "active",
  "limit": 200
}
```

**All ads of a Facebook advertiser page**: Every ad (active and inactive) of the Nike Facebook page in all countries, with text, creatives, carousel cards, dates and page likes. Replace the page with any competitor's page ID or Facebook URL. Export to JSON, CSV or Excel.

```json
{
  "pages": [
    "https://www.facebook.com/nike"
  ],
  "country": "ALL",
  "active_status": "all",
  "limit": 300
}
```

**Political ads with spend and impressions**: Political and issue ads in the United States that mention a keyword (election), including Meta's spend and impressions ranges, currency and who paid for them. Change keyword and country. Export to JSON, CSV or Excel.

```json
{
  "queries": [
    "election"
  ],
  "country": "US",
  "ad_type": "political_and_issue_ads",
  "active_status": "all",
  "limit": 100
}
```

## Output

One dataset item per result. Main fields: `page_name`, `start_date`, `end_date`, `is_active`, `display_format`, `body_text`, `platforms`, `ad_library_url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID, `facebook-ads:<ad archive id>` |
| `ad_archive_id` | string | Meta's ad archive ID, the `id=` of the ad's Ad Library link |
| `ad_library_url` | string | Link to the ad in the Ad Library |
| `page_id` | string | ID of the Facebook page that runs the ad |
| `page_name` | string | Name of the advertiser page |
| `page_url` | string | Facebook page URL |
| `page_profile_picture_url` | string | Profile picture of the page (60 px, expiring Meta CDN link) |
| `page_categories` | array | Facebook categories of the page |
| `page_like_count` | integer | Likes (followers) of the page |
| `byline` | string | `Paid for by` name of political and issue ads, else null |
| `disclaimer` | string | Disclaimer label of political and issue ads, e.g. `PAID_FOR_BY`, else null |
| `is_active` | boolean | Whether the ad is running now |
| `start_date` | string | First day the ad ran, YYYY-MM-DD |
| `end_date` | string | Last day the ad ran or was seen running, YYYY-MM-DD (about today for an active ad) |
| `platforms` | array | Where the ad runs: `facebook`, `instagram`, `messenger`, `audience_network`, `threads` |
| `display_format` | string | `IMAGE`, `VIDEO`, `CAROUSEL`, `DCO` (several creative variants) or `DPA` (dynamic product ad) |
| `body_text` | string | Primary text of the ad |
| `title` | string | Headline of the ad |
| `link_url` | string | Landing page URL of the ad |
| `link_description` | string | Link description under the headline |
| `caption` | string | Link caption, usually the landing page's domain |
| `cta_text` | string | Call-to-action button text |
| `cta_type` | string | Call-to-action type |
| `image_urls` | array | Image URLs of the ad (Meta CDN, expire after some days) |
| `videos` | array | Videos of the ad: `hd_url`, `sd_url`, `preview_image_url` |
| `cards` | array | Carousel / product cards: `title`, `body`, `link_url`, `caption`, `link_description`, `cta_text`, `image_url`, `video_url`, `video_preview_image_url` |
| `collation_count` | integer | Number of ads with the same creative that Meta groups under this one (null = just this ad) |
| `collation_id` | string | ID shared by the grouped ads |
| `currency` | string | Currency of `spend` (political and issue ads only) |
| `spend` | string | Spend range Meta shows, e.g. `$600K - $700K` (political and issue ads only) |
| `impressions` | string | Impressions range Meta shows, e.g. `>1M` (political and issue ads only) |
| `reach_estimate` | string | Estimated reach (political and issue ads only) |
| `targeted_countries` | array | Countries the ad targeted or reached, where Meta states them |
| `contains_ai_media` | boolean | Whether the advertiser flagged AI-generated media |
| `scraped_at` | string | When the run collected the ad, UTC ISO 8601 |

## Price

Pay per result: $0.10 per 1,000 ads on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Facebook Ads Library Scraper](https://apify.com/carabain-digital/facebook-ads-library?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Facebook Ads Library Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/facebook-ads-library/)
