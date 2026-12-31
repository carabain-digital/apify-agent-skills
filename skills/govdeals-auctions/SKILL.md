---
name: govdeals-auctions
description: "Scrape live GovDeals auctions (govdeals.com), the US government surplus marketplace: vehicles, trucks, equipment, electronics, real estate. Current bid, bid count, end time, location, seller agency, photos. Filter by keyword, category, state, price. Runs the Apify Actor carabain-digital/govdeals-auctions. Use for tasks like: GovDeals trucks ending soon, with current bids; GovDeals generators in Texas."
---

# GovDeals Auction Scraper

Scrape live GovDeals auctions (govdeals.com), the US government surplus marketplace: vehicles, trucks, equipment, electronics, real estate. Current bid, bid count, end time, location, seller agency, photos. Filter by keyword, category, state, price.

Runs on Apify as the Actor [`carabain-digital/govdeals-auctions`](https://apify.com/carabain-digital/govdeals-auctions?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 3,333 govdeals lots with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~govdeals-auctions/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~govdeals-auctions/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"category": "Trucks", "sort": "ending_soonest", "limit": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/govdeals-auctions").call(run_input={'category': 'Trucks', 'sort': 'ending_soonest', 'limit': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/govdeals-auctions`.

## Input

| Field | Type | Description |
|---|---|---|
| `keyword` | string | Search words, matched against the lot title, description and make. Leave empty for every lot. Example: `bucket truck`, `generator`, `Ford F-150`. |
| `category` | string | GovDeals category name at any level. Example: `Transportation`, `Trucks`, `Pickup Trucks`, `Passenger Vehicles`, `Forklifts`, `Generators & Components`, `Boats, Marine Vessels and Supplies`. |
| `state` | string | Two-letter US state or Canadian province code; several separated by commas run as separate searches (the limit applies to the total). Example: `TX`, `TX, CA, FL`, `ON`. |
| `min_price` | integer | Lowest current bid, in dollars. Applied after fetching, so a narrow range scans more lots. Example: `1000`. |
| `max_price` | integer | Highest current bid, in dollars. Example: `20000`. |
| `sort` | string | Order of the lots. `ending_soonest` is the one for bargain hunting right before the close. Values: `newest`, `ending_soonest`, `price_low`, `price_high`. Default: `"newest"`. |
| `limit` | integer | Stop after this many lots. GovDeals has about 25,000 open lots. Example: `100`. Default: `100`. |
| `includeDetails` | boolean | Also open each lot: full description, VIN or serial number, odometer or hours, title status, condition, quantity, pickup address, all photos, attribute table, inspection and removal instructions. Adds $1.00 per 1,000 lots on top of the base price. One extra request per lot (about 1 s per 10 lots). Default: `false`. |

## Examples

**GovDeals trucks ending soon, with current bids**: Scrape government surplus trucks on GovDeals that close first: current bid, bid count, end time, city, state and the selling agency. Run it daily to catch bargains before the close. Export to JSON, CSV or Excel.

```json
{
  "category": "Trucks",
  "sort": "ending_soonest",
  "limit": 100
}
```

**GovDeals generators in Texas**: Scrape generators for sale on GovDeals in Texas with the current bid, bid count, end time, location and agency. Add the full details for the description, serial number and photos. Good for resellers and contractors.

```json
{
  "keyword": "generator",
  "state": "TX",
  "limit": 100
}
```

## Output

One dataset item per result. Main fields: `auction_end`, `title`, `current_bid`, `bid_count`, `city`, `state`, `seller_name`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable lot ID, `govdeals:<seller id>-<asset id>` |
| `source` | string | Short site name (govdeals) |
| `url` | string | Lot page on govdeals.com |
| `title` | string | Lot title as the agency wrote it |
| `make` | string | Make or brand (vehicles and equipment) |
| `model` | string | Model |
| `year` | integer | Model year |
| `category` | string | GovDeals category of the lot, e.g. Pickup Trucks, Generators & Components |
| `category_id` | string | GovDeals category code |
| `status` | string | `live` (open for bids) or `closed` |
| `price` | number | Current high bid (or the opening bid when nobody has bid yet), USD or CAD, same as `current_bid` |
| `price_currency` | string | USD or CAD |
| `price_type` | string | Always `auction` |
| `current_bid` | number | Current high bid |
| `bid_count` | integer | Number of bids placed so far |
| `bid_increment` | number | Minimum bid step |
| `buyers_premium_pct` | number | Buyer's premium on top of the winning bid, percent |
| `has_reserve` | boolean | Whether the lot has a reserve price |
| `reserve_met` | boolean | Whether the reserve is met (null without reserve) |
| `auction_start` | string | Auction start, UTC ISO |
| `auction_end` | string | Scheduled auction end, UTC ISO (extends when late bids come in) |
| `city` | string | City where the lot sits |
| `state` | string | Two-letter US state or Canadian province |
| `state_name` | string | State or province name |
| `postcode` | string | ZIP or postal code |
| `country` | string | US or CA |
| `seller_name` | string | Selling agency (city, county, school, police...) |
| `seller_id` | integer | GovDeals seller account id |
| `image_url` | string | Main photo |
| `image_urls` | array | Photo URLs (the main photo without details, the whole gallery with the details add-on) |
| `watchers` | integer | Number of bidders watching the lot, when GovDeals shows it |
| `views` | integer | Page views of the lot |
| `scraped_at` | string | When the item was scraped, UTC ISO |
| `details_fetched` | boolean | True when the Full details add-on enriched the item |
| `description` | string | Full description (details add-on) |
| `vin` | string | VIN or serial number (details add-on) |
| `condition` | string | Condition as the seller gave it (details add-on) |
| `title_status` | string | Title status, e.g. Clean Title (details add-on) |
| `meter_reading` | integer | Odometer or hour meter reading (details add-on) |
| `meter_unit` | string | mi, km or hours (details add-on) |
| `quantity` | integer | Quantity in the lot (details add-on) |
| `category_path` | array | Category breadcrumb, e.g. Transportation, Trucks, Bucket Trucks (details add-on) |
| `address` | string | Pickup street address when the seller shows it (details add-on) |
| `lat` | number | Latitude of the pickup location (details add-on) |
| `lon` | number | Longitude of the pickup location (details add-on) |
| `will_ship` | boolean | Whether the seller ships (details add-on) |
| `inspection_instructions` | string | How to inspect the lot (details add-on) |
| `removal_instructions` | string | Pickup / removal rules (details add-on) |
| `attributes` | object | Attribute table of the lot: engine, body style, odometer, lot number... (details add-on) |

## Price

Pay per result: $1.50 per 1,000 govdeals lots on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $1.00 per 1,000. One lot enriched with its detail data: full description, VIN or serial number, odometer or hours, title status, condition, quantity, pickup address, all photos, attribute table, inspection and removal instructions.

Store page, reviews and full documentation: [GovDeals Auction Scraper](https://apify.com/carabain-digital/govdeals-auctions?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [GovDeals Auction Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/govdeals-auctions/)
