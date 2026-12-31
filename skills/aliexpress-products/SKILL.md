---
name: aliexpress-products
description: "Scrape AliExpress search and category results by keyword or URL: title, price, original price, discount, rating, units sold, store name, delivery estimate, images and product link. Sort by orders or price, filter by price. Up to 3,600 products per search. No login. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/aliexpress-products. Use for tasks like: Best-selling phone cases; Cheap USB cables, price-sorted; Compare prices for several keywords."
---

# AliExpress Products Scraper

Scrape AliExpress search and category results by keyword or URL: title, price, original price, discount, rating, units sold, store name, delivery estimate, images and product link. Sort by orders or price, filter by price. Up to 3,600 products per search. No login. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/aliexpress-products`](https://apify.com/carabain-digital/aliexpress-products?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 8,064 products with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~aliexpress-products/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~aliexpress-products/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["phone case"], "sort": "orders", "limit": 200}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/aliexpress-products").call(run_input={'keywords': ['phone case'], 'sort': 'orders', 'limit': 200})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/aliexpress-products`.

## Input

| Field | Type | Description |
|---|---|---|
| `keywords` | array | Search terms, one per line (or comma-separated). Each one is searched on AliExpress and paged up to the limit. Leave empty when you give Search URLs. Example: `phone case`, `usb cable`. |
| `start_urls` | array | Optional. AliExpress search or category URLs copied from the browser, to keep filters this form does not have (brand, ship-from, category). Their own sort and filters are kept. Product pages are not supported. Example: `https://www.aliexpress.com/w/wholesale-ssd.html?SearchText=ssd`. Format: `[{"url": "https://..."}]`. |
| `sort` | string | Order of the results for keywords. Example: `orders`. Values: `default`, `orders`, `price_asc`, `price_desc`, `newest`. Default: `"default"`. |
| `min_price` | number | Only products priced at least this much, for keywords. Example: `5`. |
| `max_price` | number | Only products priced at most this much, for keywords. Example: `20`. |
| `free_shipping` | boolean | Only products with free shipping, for keywords. Example: `true`. Default: `false`. |
| `limit` | integer | Stop after this many products in total, shared evenly across the keywords and URLs. AliExpress shows at most 60 pages of 60 for one search (about 3,600, fewer after duplicates), so use several keywords or price ranges for more. Example: `500`. Default: `100`. |

## Examples

**Best-selling phone cases**: The AliExpress phone cases with the most orders: price, discount, rating, units sold, store, delivery estimate and images. Change the keyword or the limit to track any product niche. Export to JSON, CSV or Excel.

```json
{
  "keywords": [
    "phone case"
  ],
  "sort": "orders",
  "limit": 200
}
```

**Cheap USB cables, price-sorted**: AliExpress USB cables between $1 and $5, cheapest first, with discount, rating, units sold and delivery estimate. Change the keyword and the price range for any category. Export to JSON, CSV or Excel.

```json
{
  "keywords": [
    "usb cable"
  ],
  "sort": "price_asc",
  "min_price": 1,
  "max_price": 5,
  "limit": 200
}
```

**Compare prices for several keywords**: Search several AliExpress keywords in one run (LED strip, smart watch, earbuds) and get price, original price, discount and units sold per product, to monitor prices or find dropshipping candidates. Export to JSON, CSV or Excel.

```json
{
  "keywords": [
    "led strip",
    "smart watch",
    "wireless earbuds"
  ],
  "limit": 300
}
```

## Output

One dataset item per result. Main fields: `title`, `price`, `original_price`, `discount_percent`, `rating`, `units_sold`, `store_name`, `ships_from`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `aliexpress:<product id>` |
| `product_id` | string | AliExpress product ID (the number in `/item/<id>.html`) |
| `url` | string | Product page on AliExpress |
| `title` | string | Product title |
| `price` | number | Current (sale) price for one unit in `currency` |
| `original_price` | number | Price before the discount (null when not discounted) |
| `discount_percent` | number | Discount in percent |
| `currency` | string | Currency code (the Actor requests USD) |
| `rating` | number | Average star rating, 0-5 (null for products without reviews) |
| `units_sold` | integer | Units sold, the exact count behind the rounded text (`1,000+ sold` can be 1752) |
| `units_sold_text` | string | Units sold as AliExpress shows it |
| `store_name` | string | Store name. AliExpress shows it for about half of the results (promoted ones); null otherwise |
| `ships_from` | string | Ship-from country code when AliExpress gives it |
| `delivery_days_min` | integer | Estimated delivery, fastest days (when shown) |
| `delivery_days_max` | integer | Estimated delivery, slowest days (when shown) |
| `delivery_date_from` | string | Estimated delivery from, `YYYY-MM-DD` |
| `delivery_date_to` | string | Estimated delivery until, `YYYY-MM-DD` |
| `is_choice` | boolean | AliExpress Choice product (fast, tracked shipping) |
| `is_ad` | boolean | Promoted result (advertisement) |
| `tags` | array | Deal and shipping labels shown on the card, e.g. `Fastest delivery in 7 days`, `Extra 2% off with coins` |
| `category_id` | string | AliExpress category ID(s), comma-separated |
| `image` | string | Main image |
| `images` | array | Up to 6 image URLs |
| `query` | string | The keyword or URL this row came from |
| `page` | integer | Result page the product was on (60 products a page) |
| `rank` | integer | Position within its search (1 = first) |
| `source` | string | Always `aliexpress` |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.62 per 1,000 products on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [AliExpress Products Scraper](https://apify.com/carabain-digital/aliexpress-products?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [AliExpress Products Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/aliexpress-products/)
