---
name: craigslist-listings
description: "Scrape Craigslist in every category: for sale, apartments and rooms, jobs, services, gigs, community. Price, pay, bedrooms, place, photos, newest first, any US, Canada or world area. Add-on: full description, attributes and street address. Runs the Apify Actor carabain-digital/craigslist-listings. Use for tasks like: Craigslist apartments in Austin, 2+ bedrooms under $2,500; Craigslist software jobs in Seattle with full descriptions; Craigslist free stuff in New York and Chicago."
---

# Craigslist Listings Scraper

Scrape Craigslist in every category: for sale, apartments and rooms, jobs, services, gigs, community. Price, pay, bedrooms, place, photos, newest first, any US, Canada or world area. Add-on: full description, attributes and street address.

Runs on Apify as the Actor [`carabain-digital/craigslist-listings`](https://apify.com/carabain-digital/craigslist-listings?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 3,086 listings with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~craigslist-listings/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~craigslist-listings/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"location": "austin", "category": "apa", "min_bedrooms": 2, "max_price": 2500, "limit": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/craigslist-listings").call(run_input={'location': 'austin', 'category': 'apa', 'min_bedrooms': 2, 'max_price': 2500, 'limit': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/craigslist-listings`.

## Input

| Field | Type | Description |
|---|---|---|
| `category` | string | What to search: a whole section (`sss` for sale, `hhh` housing, `jjj` jobs, `bbb` services, `ggg` gigs, `ccc` community, `eee` events) or one subcategory such as apartments (`apa`), electronics (`ela`), furniture (`fua`) or software jobs (`sof`). The code is the last part of the URL on craigslist.org (`/search/apa`). Any other category: paste a search URL below. Ignored when you give search URLs. Values: `sss`, `hhh`, `jjj`, `bbb`, `ggg`, `ccc`, `eee`, `ata`, `ppa`, `ara`, `sna`, `pta`, `wta`, `baa`, `bar`, `bia`, `bip`, `boo`, `bka`, `bfa`, `cta`, `ema`, `moa`, `cla`, `cba`, `syp`, `sya`, `ela`, `gra`, `fua`, `zip`, `foa`, `gms`, `hva`, `hsa`, `jwa`, `maa`, `mpa`, `mca`, `msa`, `pha`, `rva`, `sga`, `tia`, `tla`, `taa`, `trb`, `vga`, `avo`, `wan`, `apa`, `roo`, `sub`, `off`, `prk`, `vac`, `rea`, `hou`, `swp`, `acc`, `ofc`, `egr`, `med`, `sci`, `bus`, `csr`, `edu`, `fbh`, `lab`, `gov`, `hea`, `hum`, `lgl`, `mnu`, `mar`, `npo`, `rej`, `ret`, `sls`, `spa`, `sec`, `trd`, `sof`, `sad`, `tch`, `trp`, `tfr`, `web`, `wri`, `etc`, `res`, `aos`, `bts`, `cps`, `crs`, `evs`, `fgs`, `fns`, `hss`, `lbs`, `lgs`, `lss`, `mas`, `pas`, `rts`, `sks`, `trv`, `hws`, `cys`, `cms`, `wet`, `crg`, `cwg`, `cpg`, `dmg`, `evg`, `lbg`, `tlg`, `wrg`, `act`, `ats`, `kid`, `laf`, `com`, `grp`, `vnn`, `mis`, `muc`, `pet`, `pol`, `rid`, `vol`, `rnr`, `eve`, `cls`. Default: `"sss"`. |
| `location` | string | The Craigslist area to search: the subdomain of https://<area>.craigslist.org or the city name. Several areas, comma-separated, are searched one after the other and merged newest first. Craigslist has no nationwide search. Example: `sfbay`, `newyork, losangeles, chicago`, `Portland, OR`, `london`, `toronto`. Over 700 areas in the US, Canada, Europe, Asia and more. Ignored when you give search URLs. |
| `keyword` | string | Search words, like the site's search box. Example: `standing desk`, `studio`, `forklift operator`. |
| `title_only` | boolean | Match the keywords in the title only, not the full text. Default: `false`. |
| `min_price` | integer | Lowest price in the area's currency (rent per month in housing). Example: `100`. |
| `max_price` | integer | Highest price in the area's currency. Example: `2500`. |
| `seller_type` | string | For sale only: private sellers (`owner`) or dealers (`dealer`). Values: `any`, `owner`, `dealer`. Default: `"any"`. |
| `min_bedrooms` | integer | Housing only. Example: `2`. |
| `max_bedrooms` | integer | Housing only. Example: `3`. |
| `postal_code` | string | Only listings near this postcode, together with the radius. Example: `94103`. |
| `radius` | integer | In miles (kilometres in non-US areas); 25 when a postal code is given and this is empty. Example: `10`. |
| `posted_today` | boolean | Only listings posted today. Default: `false`. |
| `has_image` | boolean | Only listings with at least one photo. Default: `false`. |
| `start_urls` | array | Search pages copied from craigslist.org, any category; they replace the filters above and can cover several areas and categories. Example: `https://sfbay.craigslist.org/search/apa?min_price=2000&max_price=3500&min_bedrooms=2`. Filters in the URL are kept; results always come newest first. Format: `[{"url": "https://..."}]`. |
| `limit` | integer | Stop after this many listings (newest first). With several areas or URLs this is the total after merging. Example: `100`. Craigslist serves at most 10,000 listings per search. Default: `100`. |
| `includeDetails` | boolean | Also open each listing: full description, all photos, every attribute (pay, employment type, rent period, pets, laundry, ...), bedrooms, bathrooms, size, street address, ZIP code, coordinates and exact post and update time. Adds $1.00 per 1,000 listings on top of the base price. One extra request per listing (about 1 second per 7 listings). Default: `false`. |

## Examples

**Craigslist apartments in Austin, 2+ bedrooms under $2,500**: Scrape the newest apartments for rent in Austin from Craigslist with 2 or more bedrooms and a rent up to $2,500: rent, bedrooms, size, neighbourhood and photos. Run it on a schedule to catch new rentals first. Export to JSON, CSV or Excel.

```json
{
  "location": "austin",
  "category": "apa",
  "min_bedrooms": 2,
  "max_price": 2500,
  "limit": 100
}
```

**Craigslist software jobs in Seattle with full descriptions**: Scrape the newest software, QA and database job posts from Craigslist Seattle with pay, employer, employment type and the full job description. Run it daily to monitor the local tech job market. Export to JSON, CSV or Excel.

```json
{
  "location": "seattle",
  "category": "sof",
  "limit": 100,
  "includeDetails": true
}
```

**Craigslist free stuff in New York and Chicago**: Scrape the newest free items listed on Craigslist in New York and Chicago, newest first, with place and photos. Run it often to grab free furniture and appliances before others do. Export to JSON, CSV or Excel.

```json
{
  "location": "newyork, chicago",
  "category": "zip",
  "has_image": true,
  "limit": 100
}
```

## Output

One dataset item per result. Main fields: `listed_at`, `title`, `category_name`, `price`, `compensation`, `city`, `region`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable listing ID, `craigslist:<post id>` |
| `source` | string | Always `craigslist` |
| `url` | string | Public listing URL (craigslist.org/view/d/...) |
| `title` | string | Listing title as posted |
| `category` | string | Subcategory code of the listing, e.g. `apa`, `ela`, `trd`, `lbg` |
| `category_name` | string | Subcategory name, e.g. `apartments / housing for rent` |
| `section` | string | Section: for sale, housing, jobs, services, gigs, community, events |
| `price` | number | Price (rent per month in housing) in the area's currency; null when the listing has none (jobs, services, gigs) |
| `currency` | string | Currency of the price (USD, CAD, GBP, ...) |
| `price_text` | string | Price as shown on the site, e.g. `$3,500` |
| `compensation` | string | Pay as written by the poster (jobs and gigs), e.g. `$25 per hour` |
| `job_title` | string | Job title (jobs) |
| `employer` | string | Employer or company name (jobs) |
| `bedrooms` | integer | Bedrooms (housing; 0 = studio) |
| `bathrooms` | number | Bathrooms (housing, details add-on) |
| `sqft` | integer | Size in square feet (square metres in non-US areas) (housing) |
| `odometer` | integer | Odometer reading (vehicles) |
| `seller_type` | string | `owner` or `dealer` for for-sale subcategories that distinguish them |
| `city` | string | Place the poster typed (a town or neighbourhood) |
| `address` | string | Street address, town, state and ZIP when the poster gave one (details add-on) |
| `postcode` | string | ZIP or postal code (details add-on) |
| `region` | string | State or province |
| `country` | string | Country code, e.g. `US` |
| `lat` | number | Latitude (approximate) |
| `lon` | number | Longitude (approximate) |
| `listed_at` | string | Posting time (UTC); reposts and renewals move it forward |
| `updated_at` | string | Last update time (UTC, details add-on) |
| `image_urls` | array | Photo URLs (all photos with the details add-on) |
| `description` | string | Full listing text (details add-on) |
| `attributes` | object | All attributes of the listing page, name to text, e.g. `rent_period`, `laundry`, `employment_type` (details add-on) |
| `area` | string | Craigslist area (subdomain) searched, e.g. `sfbay` |
| `area_name` | string | Area name, e.g. `SF bay area` |
| `subarea` | string | Sub-area abbreviation, e.g. `sfc` |
| `post_id` | integer | Craigslist post id |
| `uuid` | string | Craigslist listing uuid (last part of the URL) |
| `details_fetched` | boolean | True when the details add-on read the listing page |
| `scraped_at` | string | UTC time of the scrape |

## Price

Pay per result: $1.62 per 1,000 listings on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $1.00 per 1,000. One listing enriched with its listing page: full description, all photos, every attribute (pay, employment type, rent period, pets, laundry, ...), bedrooms, bathrooms, size, street address, ZIP code, coordinates and exact post and update time.

Store page, reviews and full documentation: [Craigslist Listings Scraper](https://apify.com/carabain-digital/craigslist-listings?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Craigslist Listings Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/craigslist-listings/)
