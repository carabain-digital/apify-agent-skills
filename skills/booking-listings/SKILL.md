---
name: booking-listings
description: "Scrape Booking.com search results: property name, price for your dates, per-night price, discount, stars, review score, address, coordinates, free cancellation and breakfast for any destination. No login. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/booking-listings. Use for tasks like: Hotels in Amsterdam (30 days ahead); Hotels in Paris and London in USD; Up to 300 properties in Barcelona, 4 adults."
---

# Booking.com Listings Scraper

Scrape Booking.com search results: property name, price for your dates, per-night price, discount, stars, review score, address, coordinates, free cancellation and breakfast for any destination. No login. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/booking-listings`](https://apify.com/carabain-digital/booking-listings?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 1,392 propertys with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~booking-listings/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~booking-listings/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"locations": ["Amsterdam"], "maxItems": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/booking-listings").call(run_input={'locations': ['Amsterdam'], 'maxItems': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/booking-listings`.

## Input

| Field | Type | Description |
|---|---|---|
| `locations` | array | Places to search, one per line: a city, a region, a country or a landmark as you would type it into Booking.com. Each line is one search (use a new line, not a comma, between places). Example: `Amsterdam`, `Paris, France`, `Algarve`. |
| `checkIn` | string | Date as `YYYY-MM-DD`. Leave empty for 30 days from today. Booking.com takes bookings up to about 16 months ahead. Example: `2027-03-15`. |
| `checkOut` | string | Date as `YYYY-MM-DD`, after the check-in, at most 30 nights. Leave empty for one night. Example: `2027-03-18`. |
| `adults` | integer | Adults for the stay. Example: `2`. Default: `2`. |
| `rooms` | integer | Rooms for the stay. Prices are for all rooms together. Example: `1`. Default: `1`. |
| `currency` | string | 3-letter currency code for the prices. Example: `USD`, `GBP`, `EUR`. Default: `"EUR"`. |
| `language` | string | Booking.com language code for property types, labels and the links. Example: `en-gb`, `en-us`, `nl`, `de`, `fr`. Default: `"en-gb"`. |
| `maxItems` | integer | Stops after this many properties per destination. Booking.com lists up to about 1,000 per search, about 25 per page. Example: `200`. Default: `50`. |

## Examples

**Hotels in Amsterdam (30 days ahead)**: Up to 100 Booking.com properties in Amsterdam for one night, 30 days from today, 2 adults, with the stay price, stars, review score, free cancellation and breakfast. Change the destination, dates and currency. Export to JSON, CSV or Excel.

```json
{
  "locations": [
    "Amsterdam"
  ],
  "maxItems": 100
}
```

**Hotels in Paris and London in USD**: Booking.com properties in Paris and London for one night 30 days from today, in USD, with the stay price, per-night price, discount, stars and review score. Set check-in and check-out for your own stay. Compare prices per city.

```json
{
  "locations": [
    "Paris",
    "London"
  ],
  "currency": "USD",
  "maxItems": 100
}
```

**Up to 300 properties in Barcelona, 4 adults**: Up to 300 Booking.com properties in Barcelona for 4 adults in 2 rooms, one night 30 days from today, in Euro, with the stay price, free cancellation and breakfast flags. Add dates to monitor your own stay.

```json
{
  "locations": [
    "Barcelona"
  ],
  "adults": 4,
  "rooms": 2,
  "maxItems": 300
}
```

## Output

One dataset item per result. Main fields: `name`, `property_type`, `stars`, `review_score`, `review_count`, `price`, `price_per_night`, `currency`, `original_price`, `free_cancellation`, `breakfast_included`, `city`, `check_in`, `check_out`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `booking:<Booking.com property id>` |
| `name` | string | Property name |
| `url` | string | Booking.com page of the property for the searched dates, currency and language |
| `rank` | integer | Position in Booking.com's result list for this location (1 = first, 'Our top picks' order) |
| `query` | string | The location this property was found for |
| `property_type` | string | Property type as Booking.com labels it in the chosen language (Hotels, Apartments, Hostels, ...) |
| `property_type_id` | integer | Booking.com's accommodation type id (204 = hotel, 201 = apartment, 203 = hostel) |
| `stars` | number | Star class (1-5) given by the property; null when unrated |
| `review_score` | number | Guest review score, 1-10; null without reviews |
| `review_count` | integer | Number of guest reviews |
| `review_label` | string | Booking.com's word for the score |
| `address` | string | Street address |
| `city` | string | City |
| `district` | string | Neighbourhood and city as shown on the result card |
| `country_code` | string | 2-letter country code |
| `latitude` | number | Latitude |
| `longitude` | number | Longitude |
| `distance_from_centre` | string | Distance to the centre as Booking.com writes it |
| `distance_from_centre_km` | number | The same distance in km |
| `price` | number | Price for the whole stay (all nights and rooms) in `currency`, including taxes and charges as Booking.com shows it; null when no room is available for the dates |
| `currency` | string | 3-letter currency code of the prices |
| `price_per_night` | number | `price` divided by `nights` |
| `nights` | integer | Number of nights searched |
| `original_price` | number | Price for the stay before the discount (struck-through price) when the property shows one; null otherwise |
| `discount_names` | array | Names of the discounts applied, e.g. `Early Booker Deal`, `Genius discount` |
| `free_cancellation` | boolean | True when the listed room can be cancelled for free |
| `breakfast_included` | boolean | True when breakfast is included in the listed price |
| `genius_discount` | number | Amount of the Genius member discount already deducted from `price` (Booking.com shows it to everyone as a 'members-only price'); null when the property has none |
| `sold_out` | boolean | True when the property has no availability for the dates |
| `room_type` | string | Name of the room the price is for |
| `image` | string | Main photo URL |
| `check_in` | string | Check-in date searched |
| `check_out` | string | Check-out date searched |
| `adults` | integer | Adults searched |
| `rooms` | integer | Rooms searched |
| `scraped_at` | string | When the row was collected, UTC ISO 8601 |

## Price

Pay per result: $3.59 per 1,000 propertys on the Apify Free plan, less on paid plans, plus $0.025 per run start per GB of memory ($0.10 on the Free plan). No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Booking.com Listings Scraper](https://apify.com/carabain-digital/booking-listings?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Booking.com Listings Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/booking-listings/)
