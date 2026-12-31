---
name: amazon-bestsellers
description: "Scrape Amazon Best Sellers, New Releases and Movers & Shakers per category on 21 marketplaces (.com, .co.uk, .de, .nl, .fr, .it, .es, .co.jp, ...): rank, ASIN, title, price, rating, review count and image. Top 100 per category, with subcategories. Runs the Apify Actor carabain-digital/amazon-bestsellers. Use for tasks like: Amazon US best sellers: top 100 of every department; Amazon DE and UK electronics best sellers with subcategories."
---

# Amazon Best Sellers Scraper

Scrape Amazon Best Sellers, New Releases and Movers & Shakers per category on 21 marketplaces (.com, .co.uk, .de, .nl, .fr, .it, .es, .co.jp, ...): rank, ASIN, title, price, rating, review count and image. Top 100 per category, with subcategories.

Runs on Apify as the Actor [`carabain-digital/amazon-bestsellers`](https://apify.com/carabain-digital/amazon-bestsellers?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,555 product in a lists with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~amazon-bestsellers/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~amazon-bestsellers/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"marketplace": "amazon.com", "list_type": "bestsellers", "limit": 3000}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/amazon-bestsellers").call(run_input={'marketplace': 'amazon.com', 'list_type': 'bestsellers', 'limit': 3000})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/amazon-bestsellers`.

## Input

| Field | Type | Description |
|---|---|---|
| `marketplace` | string | Amazon site to read. The Actor looks like a local visitor, so prices come in that marketplace's currency. Example: `amazon.de`. Values: `amazon.com`, `amazon.ca`, `amazon.com.mx`, `amazon.com.br`, `amazon.co.uk`, `amazon.de`, `amazon.fr`, `amazon.it`, `amazon.es`, `amazon.nl`, `amazon.pl`, `amazon.se`, `amazon.com.be`, `amazon.com.tr`, `amazon.ae`, `amazon.sa`, `amazon.eg`, `amazon.co.jp`, `amazon.in`, `amazon.com.au`, `amazon.sg`. Default: `"amazon.com"`. |
| `list_type` | string | Best Sellers (top 100 by sales, updated hourly) or New Releases (top 100 new products). Movers & Shakers (biggest 24 h rank gainers) was an empty list on every marketplace when we tested it (2026-11-30), so it returns nothing for now. Values: `bestsellers`, `movers-and-shakers`, `new-releases`. Default: `"bestsellers"`. |
| `categories` | array | Category slugs, node paths or full list URLs, one per line. Take them from the Amazon URL: `https://www.amazon.com/gp/bestsellers/electronics/` is `electronics`, a subcategory is `electronics/172282`. A full URL (also of another marketplace or list) works as it is. Leave empty for every top-level department of the marketplace. |
| `includeSubcategories` | boolean | Also read the direct subcategories of every category (one level down), each with its own top 100. Example: `electronics` adds Headphones, Camera & Photo, Cell Phones and so on. Stops at the max items limit. Default: `false`. |
| `limit_per_category` | integer | Rank 1 to this number of every list. Amazon lists 100 per category on two pages; 50 or less needs one page. Example: `20` for the top 20. Default: `100`. |
| `limit` | integer | Stop after this many items in total, over all categories. Example: `1000`. Default: `100`. |

## Examples

**Amazon US best sellers: top 100 of every department**: The 100 best-selling products of every top-level department on amazon.com (about 30 departments) with rank, ASIN, price, rating and review count. Run it daily to track the market. Export to JSON, CSV or Excel.

```json
{
  "marketplace": "amazon.com",
  "list_type": "bestsellers",
  "limit": 3000
}
```

**Amazon DE and UK electronics best sellers with subcategories**: Top 100 best sellers in Electronics on amazon.de and its subcategories (headphones, cameras, phones, ...), in euros. Compare with amazon.co.uk by switching the marketplace. Export to JSON, CSV or Excel.

```json
{
  "marketplace": "amazon.de",
  "list_type": "bestsellers",
  "categories": [
    "electronics"
  ],
  "includeSubcategories": true,
  "limit": 1500
}
```

## Output

One dataset item per result. Main fields: `rank`, `title`, `price`, `price_currency`, `rating`, `reviews_count`, `asin`, `category`, `marketplace`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID, `amazon:<marketplace>:<list>:<category path>:<ASIN>` |
| `source` | string | Always `amazon` |
| `marketplace` | string | Amazon marketplace the list comes from |
| `list_type` | string | `bestsellers`, `new-releases` or `movers-and-shakers` |
| `category` | string | Name of the category in the marketplace's language (null if Amazon shows none) |
| `category_path` | string | Category path as used in the Amazon URL: a slug or node ids, empty for all departments |
| `category_url` | string | Page 1 of the list on Amazon |
| `rank` | integer | Position in the list, 1 = best. Best Sellers are updated hourly; New Releases and Movers & Shakers about daily |
| `asin` | string | Amazon Standard Identification Number of the product |
| `title` | string | Product title as shown in the list (in the marketplace's language) |
| `url` | string | Product page on that marketplace |
| `image_url` | string | Product image (about 300 px) |
| `price` | number | Price shown in the list in the marketplace's currency; null when the product has no buy-box price (unavailable, or sold by third parties only) |
| `price_currency` | string | ISO currency code of the marketplace; null when `price` is null |
| `price_text` | string | Price as Amazon shows it |
| `rating` | number | Average star rating, 1-5; null without reviews |
| `reviews_count` | integer | Number of ratings; null without reviews |
| `previous_rank` | integer | Movers & Shakers only: rank 24 hours ago; null on the other lists |
| `rank_change_pct` | number | Movers & Shakers only: rank gain in percent over 24 hours; null on the other lists |
| `scraped_at` | string | When the run collected the item, UTC ISO 8601 |

## Price

Pay per result: $0.90 per 1,000 product in a lists on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Amazon Best Sellers Scraper](https://apify.com/carabain-digital/amazon-bestsellers?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Amazon Best Sellers Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/amazon-bestsellers/)
