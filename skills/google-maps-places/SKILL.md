---
name: google-maps-places
description: "Scrape Google Maps places: search terms in any city or Maps URLs. Name, category, address, coordinates, phone, website, rating, reviews count, opening hours, status and Maps link per place. Up to ~200 per search. No login. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/google-maps-places. Use for tasks like: Restaurants in Utrecht from Google Maps; Dentists in Berlin and Amsterdam leads."
---

# Google Maps Places Scraper

Scrape Google Maps places: search terms in any city or Maps URLs. Name, category, address, coordinates, phone, website, rating, reviews count, opening hours, status and Maps link per place. Up to ~200 per search. No login. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/google-maps-places`](https://apify.com/carabain-digital/google-maps-places?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 50,000 places with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~google-maps-places/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~google-maps-places/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"searchTerms": ["restaurant"], "location": "Utrecht", "maxResults": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/google-maps-places").call(run_input={'searchTerms': ['restaurant'], 'location': 'Utrecht', 'maxResults': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/google-maps-places`.

## Input

| Field | Type | Description |
|---|---|---|
| `searchTerms` | array | What to look for, one per line. Examples: `restaurant`, `dentist`, `hotel`, `plumber`. Each term is searched in every location. |
| `location` | string | Where to search: a city, address or postcode. Several places, separated by commas: `Amsterdam, Rotterdam` (each is searched). Examples: `Utrecht`, `10115 Berlin`, `Brooklyn NY`. Needed with search terms; not needed with start URLs. A two-letter state or country code after a comma stays with its place (`Brooklyn, NY`); for other names write no comma (`Paris France`). |
| `startUrls` | array | Instead of (or besides) terms: Google Maps search URLs such as `https://www.google.com/maps/search/coffee/@40.7128,-74.006,14z` (searches that spot) or place URLs such as `https://www.google.com/maps/place/Restaurant+Carmel+Market/@52.09,5.12,17z/data=...` (one row for that place). Short `maps.app.goo.gl` links are not supported: open them and paste the full URL. Format: `[{"url": "https://..."}]`. |
| `maxResults` | integer | Maximum places per search term and location (and per search URL). Google Maps lists about 200 places per search at most; for more, use more specific terms or more locations. Example: `100`. Default: `20`. |
| `language` | string | Language of categories, opening hours and status text, as a Google code: `en`, `nl`, `de`, `fr`, `es`, `pt-BR`. Default: `"en"`. |

## Examples

**Restaurants in Utrecht from Google Maps**: The top 100 restaurants in Utrecht from Google Maps, with address, phone, website, rating, review count and opening hours. Change the term and the city for any business type and place. Export to JSON, CSV or Excel.

```json
{
  "searchTerms": [
    "restaurant"
  ],
  "location": "Utrecht",
  "maxResults": 100
}
```

**Dentists in Berlin and Amsterdam leads**: Dentists in 10115 Berlin and Amsterdam from Google Maps with phone, website, address and rating: a ready lead list. Add more terms and cities; each term is searched in every city. Export to JSON, CSV or Excel.

```json
{
  "searchTerms": [
    "dentist"
  ],
  "location": "10115 Berlin, Amsterdam",
  "maxResults": 50,
  "language": "en"
}
```

## Output

One dataset item per result. Main fields: `name`, `category`, `address`, `phone`, `website`, `rating`, `reviewsCount`, `status`, `googleMapsUrl`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `google-maps:<cid>` |
| `placeId` | string | Google place ID (ChIJ...) |
| `cid` | string | Google customer ID (cid) of the place |
| `fid` | string | Feature ID `0x...:0x...` used in Google Maps URLs |
| `name` | string | Business name |
| `category` | string | Main category |
| `categories` | array | All categories |
| `description` | string | Short tagline Google shows for the place |
| `address` | string | Full address |
| `street` | string | Street and number |
| `neighborhood` | string | Neighborhood, when Google names one |
| `city` | string | City |
| `countryCode` | string | Two-letter country code |
| `addressLines` | array | The address as Google splits it: street, postcode and city, country |
| `latitude` | number | Latitude |
| `longitude` | number | Longitude |
| `phone` | string | Phone as shown on Google Maps |
| `phoneE164` | string | Phone in international format |
| `website` | string | Website of the business |
| `rating` | number | Average star rating, 1 to 5 |
| `reviewsCount` | integer | Number of Google reviews |
| `priceLevel` | string | Price level (`$` to `$$$$`). Google's search list does not carry it, so it is usually null |
| `openingHours` | array | Opening hours per weekday: `{day, hours}`, `hours` is `Closed` or time ranges as Google writes them |
| `openingStatus` | string | Open/closed text Google shows right now, in the chosen language |
| `status` | string | `OPERATIONAL`, `CLOSED_TEMPORARILY` or `CLOSED_PERMANENTLY` |
| `timeZone` | string | IANA time zone of the place |
| `kgmid` | string | Google Knowledge Graph ID |
| `imageUrl` | string | Thumbnail of the place's main photo |
| `googleMapsUrl` | string | Link that opens the place on Google Maps |
| `searchTerm` | string | The search term (or URL query) that found the place |
| `location` | string | The location of the search; null for start URLs |
| `rank` | integer | Position in Google's result list for that search, from 1 |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.10 per 1,000 places on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Google Maps Places Scraper](https://apify.com/carabain-digital/google-maps-places?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Google Maps Places Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/google-maps-places/)
