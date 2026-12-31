---
name: woolworths-products
description: "Scrape Woolworths Australia (woolworths.com.au): prices, was-prices and specials, unit prices, stock, brand, barcode, category, ingredients and images. By search term, category or specials page. No login. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/woolworths-products. Use for tasks like: Woolworths products by search term; Woolworths half-price specials."
---

# Woolworths Australia Product Scraper

Scrape Woolworths Australia (woolworths.com.au): prices, was-prices and specials, unit prices, stock, brand, barcode, category, ingredients and images. By search term, category or specials page. No login. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/woolworths-products`](https://apify.com/carabain-digital/woolworths-products?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 9,259 products with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~woolworths-products/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~woolworths-products/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"searchTerms": ["milk", "tim tam"], "maxItemsPerSource": 50}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/woolworths-products").call(run_input={'searchTerms': ['milk', 'tim tam'], 'maxItemsPerSource': 50})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/woolworths-products`.

## Input

| Field | Type | Description |
|---|---|---|
| `searchTerms` | array | Words to search woolworths.com.au for, one per line (or comma-separated: `milk, bread`). Example: `milk`, `tim tam`, `nappies`. Each term returns up to its full result list (thousands for common words); use Max products to stop earlier. |
| `urls` | array | Pages copied from woolworths.com.au, one per line: a category (`https://www.woolworths.com.au/shop/browse/dairy-eggs-fridge/milk`), a specials page (`https://www.woolworths.com.au/shop/browse/specials/half-price`, or `/shop/browse/specials` for all special groups), a search page (`/shop/search/products?searchTerm=milk`) or one product (`/shop/productdetails/888140/woolworths-full-cream-milk`). |
| `maxItems` | integer | Stops after this many products over all searches and URLs. Example: `1000`. 36 products come per request, so 1,000 takes about 30 requests. Default: `100`. |
| `maxItemsPerSource` | integer | Optional cap for each search term and URL, so one broad term does not use the whole total. Example: `200`. |
| `onlySpecials` | boolean | Keep only products that are on special. Searches filter on Woolworths' side; on a category page the rows Woolworths marks as on special are kept. Default: `false`. |
| `onlyInStock` | boolean | Skip products that are out of stock (they have no price). Default: `false`. |
| `sortBy` | string | Order of the products within each search or category. Example: `price-asc` with Max products 50 gives the 50 cheapest. Values: `relevance`, `price-asc`, `price-desc`, `unit-price-asc`, `name`. Default: `"relevance"`. |

## Examples

**Woolworths products by search term**: The first 100 Woolworths Australia results for milk and tim tam with price, was-price, special, unit price, stock and category. Replace the terms with your own. Export to JSON, CSV or Excel.

```json
{
  "searchTerms": [
    "milk",
    "tim tam"
  ],
  "maxItemsPerSource": 50
}
```

**Woolworths half-price specials**: The first 200 half-price specials at Woolworths Australia with price, was-price, savings, unit price and category. Replace the URL with any specials page or category. Export to JSON, CSV or Excel.

```json
{
  "urls": [
    "https://www.woolworths.com.au/shop/browse/specials/half-price"
  ],
  "maxItems": 200
}
```

## Output

One dataset item per result. Main fields: `name`, `brand`, `price`, `was_price`, `is_on_special`, `promo_text`, `cup_string`, `package_size`, `in_stock`, `category`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `woolworths:<stockcode>` |
| `stockcode` | integer | Woolworths product number (stockcode) |
| `barcode` | string | Barcode (GTIN/EAN) |
| `name` | string | Product name with size |
| `brand` | string | Brand |
| `price` | number | Current price in AUD; null when the product is out of stock and has no price |
| `was_price` | number | Price before the discount; null when not discounted |
| `is_on_special` | boolean | True when Woolworths marks the product as on special |
| `savings_amount` | number | Amount saved by the special in AUD |
| `promo_type` | string | Promotion label type from the product tile, e.g. `Special`, `LowerShelfPrice` |
| `promo_text` | string | Promotion label as shown, e.g. `Save $0.50` |
| `promo_detail` | string | Extra promotion text, e.g. the previous price of a lower shelf price |
| `is_half_price` | boolean | True for half-price specials |
| `cup_price` | number | Unit price (price per cup measure) in AUD |
| `cup_measure` | string | Measure of the unit price |
| `cup_string` | string | Unit price as shown |
| `package_size` | string | Package size |
| `unit` | string | Selling unit: `Each` or `Kg` (weighed items are priced per kg) |
| `in_stock` | boolean | True when the product is in stock online |
| `is_available` | boolean | True when the product can be bought |
| `is_new` | boolean | True for products flagged New |
| `is_online_only` | boolean | True for online-only products |
| `is_promoted` | boolean | True for sponsored placements Woolworths mixes into search and category pages |
| `is_marketplace` | boolean | True for Everyday Market (third-party seller) products |
| `seller` | string | Seller of a marketplace product; null for Woolworths' own range |
| `rating` | number | Average customer rating (1-5); null without reviews |
| `rating_count` | integer | Number of ratings |
| `department` | string | Department |
| `category` | string | Category |
| `subcategory` | string | Subcategory |
| `health_star_rating` | integer | Health Star Rating (1-5) where the product has one |
| `ingredients` | string | Ingredients text |
| `allergens` | string | Allergens the product contains |
| `description` | string | Product description |
| `image` | string | Main image URL |
| `images` | array | All image URLs |
| `url` | string | Product page |
| `source` | string | Where the row came from: `search:<term>`, `browse:/<path>` or `product:<stockcode>` |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.54 per 1,000 products on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Woolworths Australia Product Scraper](https://apify.com/carabain-digital/woolworths-products?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Woolworths Australia Product Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/woolworths-products/)
