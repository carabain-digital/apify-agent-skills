---
name: made-in-china-products
description: "Scrape Made-in-China.com, the B2B supplier marketplace: products with price range, MOQ, supplier, member level, audited and factory badges, business type, location and images from any keyword. Add-on: specs, category, lead time and supplier profile. Export JSON, CSV or Excel. Runs the Apify Actor carabain-digital/made-in-china-products. Use for tasks like: LED light manufacturers on Made-in-China; Laptop bag suppliers with specs on Made-in-China."
---

# Made-in-China Products Scraper

Scrape Made-in-China.com, the B2B supplier marketplace: products with price range, MOQ, supplier, member level, audited and factory badges, business type, location and images from any keyword. Add-on: specs, category, lead time and supplier profile. Export JSON, CSV or Excel.

Runs on Apify as the Actor [`carabain-digital/made-in-china-products`](https://apify.com/carabain-digital/made-in-china-products?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 10,000 products with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~made-in-china-products/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~made-in-china-products/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keyword": "led light", "business_type": "manufacturer", "audited_only": true, "limit": 200}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/made-in-china-products").call(run_input={'keyword': 'led light', 'business_type': 'manufacturer', 'audited_only': True, 'limit': 200})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/made-in-china-products`.

## Input

| Field | Type | Description |
|---|---|---|
| `keyword` | string | What to search for, as on made-in-china.com. Example: `led light` or `laptop bag`. |
| `business_type` | string | Only products from manufacturers or from trading companies. Example: `manufacturer`. Values: `any`, `manufacturer`, `trading`. Default: `"any"`. |
| `audited_only` | boolean | Only suppliers with the Audited Supplier badge (checked by an independent inspection agency). Default: `false`. |
| `secured_trading_only` | boolean | Only products with Secured Trading Service (payment protection on platform orders). Default: `false`. |
| `limit` | integer | Stop after this many products. Example: `300`. Made-in-China serves at most 1,000 pages of 30 products (30,000) per search. Default: `100`. |
| `includeDetails` | boolean | Open every product page to add category, description, specs, lead time and the supplier's founding date, address and profile. Adds $1 per 1,000 enriched products. Slower: about 4 products per second. Default: `false`. |

## Examples

**LED light manufacturers on Made-in-China**: Scrape LED light products from audited Chinese manufacturers on Made-in-China.com: price range, MOQ, supplier and location. Export to JSON, CSV or Excel.

```json
{
  "keyword": "led light",
  "business_type": "manufacturer",
  "audited_only": true,
  "limit": 200
}
```

**Laptop bag suppliers with specs on Made-in-China**: Find laptop bag suppliers on Made-in-China.com with price, MOQ, supplier type, category, specs and lead time for sourcing and price comparison.

```json
{
  "keyword": "laptop bag",
  "limit": 100,
  "includeDetails": true
}
```

## Output

One dataset item per result. Main fields: `url`, `title`, `price_min`, `price_max`, `moq`, `supplier`, `supplier_level`, `audited_supplier`, `location`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable product id, `made-in-china:<product id>` |
| `source` | string | Short site name: made-in-china |
| `url` | string | Public product page on made-in-china.com |
| `title` | string | Product name as the supplier wrote it |
| `price_min` | number | Lowest unit price in US$ (the same as price_max when one price is shown); null when the supplier shows none |
| `price_max` | number | Highest unit price in US$ |
| `currency` | string | Always USD when a price is shown |
| `price_unit` | string | Unit the price and MOQ refer to, e.g. Piece, Sets, Tons |
| `moq` | number | Minimum order quantity, in price_unit |
| `moq_text` | string | MOQ as shown, e.g. `100 Pieces` |
| `supplier` | string | Supplier company name |
| `supplier_url` | string | Supplier showroom on made-in-china.com |
| `supplier_level` | string | Membership level, e.g. Diamond Member, Gold Member; null for none |
| `audited_supplier` | boolean | True when the supplier carries the Audited Supplier badge (checked by an independent inspection agency) |
| `leading_factory` | boolean | True for an Industry-leading Audited Factory |
| `secured_trading` | boolean | True when the product supports Secured Trading Service (payment protection) |
| `business_type` | string | Supplier type, e.g. Manufacturer/Factory, Trading Company, Manufacturer/Factory & Trading Company; null when not shown |
| `location` | string | Supplier province and country, e.g. `Guangdong, China` |
| `country` | string | ISO country of the supplier (CN) when the location is in China |
| `rating` | number | Supplier review score out of 5, when shown |
| `rating_comment` | string | Highlighted buyer review snippet, when shown |
| `has_video` | boolean | True when the product has a video |
| `image` | string | Main product image URL |
| `images` | array | Product image URLs (the search list's slider; the details add-on gives the full set) |
| `scraped_at` | string | UTC time of scraping, ISO 8601 |
| `category` | string | Add-on: category path, e.g. `Lights & Lighting > LED Outdoor Lighting > LED Street Light` |
| `description` | string | Add-on: product description |
| `specs` | object | Add-on: product specifications as name/value pairs (model, material, power, certification, ...) |
| `lead_time` | string | Add-on: lead time by order quantity, when the supplier gives one |
| `supplier_founded` | string | Add-on: supplier founding date |
| `supplier_address` | string | Add-on: supplier street address |
| `supplier_city` | string | Add-on: supplier city |
| `supplier_logo` | string | Add-on: supplier logo URL |
| `supplier_description` | string | Add-on: supplier company profile text |

## Price

Pay per result: $0.50 per 1,000 products on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $1.00 per 1,000. One product enriched with its product page: category path, description, specs, lead time and the supplier's founding date, address and profile.

Store page, reviews and full documentation: [Made-in-China Products Scraper](https://apify.com/carabain-digital/made-in-china-products?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Made-in-China Products Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/made-in-china-products/)
