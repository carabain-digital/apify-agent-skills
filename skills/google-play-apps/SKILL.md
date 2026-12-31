---
name: google-play-apps
description: "Scrape Google Play Store apps by keyword (with rank position), top charts (free, paid, grossing, by category), developer or app link, in any country and language: price, rating, installs, category, screenshots. Optional full details. No login. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/google-play-apps. Use for tasks like: Top free Photography apps on Google Play; Google Play keyword ranking tracker."
---

# Google Play Apps Scraper

Scrape Google Play Store apps by keyword (with rank position), top charts (free, paid, grossing, by category), developer or app link, in any country and language: price, rating, installs, category, screenshots. Optional full details. No login. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/google-play-apps`](https://apify.com/carabain-digital/google-play-apps?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 50,000 apps with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~google-play-apps/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~google-play-apps/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"charts": ["top-free"], "category": "PHOTOGRAPHY", "country": "us", "maxItems": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/google-play-apps").call(run_input={'charts': ['top-free'], 'category': 'PHOTOGRAPHY', 'country': 'us', 'maxItems': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/google-play-apps`.

## Input

| Field | Type | Description |
|---|---|---|
| `searchTerms` | array | Keywords to search in Google Play, one per line. Each row gets its `position` in Google's results, for ASO and keyword rank tracking. Examples: `photo editor`, `budget planner`. Google Play's web search returns at most 30 apps per keyword. |
| `charts` | array | The Google Play top charts to scrape, in rank order. Combine with Chart category to get one category's chart. Up to 200 apps per chart. |
| `category` | string | Limits the top charts to one Google Play category. Example: Photography (`PHOTOGRAPHY`). Has no effect on searches. A category can have an empty Top Paid chart. Values: `all`, `GAME`, `ART_AND_DESIGN`, `AUTO_AND_VEHICLES`, `BEAUTY`, `BOOKS_AND_REFERENCE`, `BUSINESS`, `COMICS`, `COMMUNICATION`, `DATING`, `EDUCATION`, `ENTERTAINMENT`, `EVENTS`, `FINANCE`, `FOOD_AND_DRINK`, `HEALTH_AND_FITNESS`, `HOUSE_AND_HOME`, `LIBRARIES_AND_DEMO`, `LIFESTYLE`, `MAPS_AND_NAVIGATION`, `MEDICAL`, `MUSIC_AND_AUDIO`, `NEWS_AND_MAGAZINES`, `PARENTING`, `PERSONALIZATION`, `PHOTOGRAPHY`, `PRODUCTIVITY`, `SHOPPING`, `SOCIAL`, `SPORTS`, `TOOLS`, `TRAVEL_AND_LOCAL`, `VIDEO_PLAYERS`, `WEATHER`, `GAME_ACTION`, `GAME_ADVENTURE`, `GAME_ARCADE`, `GAME_BOARD`, `GAME_CARD`, `GAME_CASINO`, `GAME_CASUAL`, `GAME_EDUCATIONAL`, `GAME_MUSIC`, `GAME_PUZZLE`, `GAME_RACING`, `GAME_ROLE_PLAYING`, `GAME_SIMULATION`, `GAME_SPORTS`, `GAME_STRATEGY`, `GAME_TRIVIA`, `GAME_WORD`, `FAMILY`. Default: `"all"`. |
| `developers` | array | All apps of a developer: Google Play developer links, numeric developer ids or developer names, one per line. Examples: `https://play.google.com/store/apps/developer?id=Spotify+AB`, `https://play.google.com/store/apps/dev?id=5700313618786177705`, `Spotify AB`. |
| `apps` | array | Single apps: Google Play links or package ids, one per line. Examples: `https://play.google.com/store/apps/details?id=com.spotify.music`, `com.whatsapp`. |
| `country` | string | Two-letter country codes, separated by commas. Every search, chart, developer and app is scraped in each: prices, ratings, availability and rank differ per country. Examples: `us`, `us,gb,de,nl`. Without it an app or developer link's own `gl` is used, else `us`. |
| `language` | string | Language of the text (category names, descriptions, release notes). Examples: `en`, `de`, `ja`, `pt-BR`. Default `en`. Default: `"en"`. |
| `maxItems` | integer | Stops each search, chart and developer after this many apps. Example: `100`. Google's own caps: 30 per search, 200 per chart; a developer has no cap (pages of 50). Default: `30`. |
| `includeDetails` | boolean | Adds the app page's data to every row: short summary, rating count and histogram (1 to 5 stars), version, release and update dates, what's new, minimum Android, developer id, email, website and address, privacy policy, data safety and a video link. Charged per row that got it, on top of the app price. Default: `false`. |

## Examples

**Top free Photography apps on Google Play**: The top 100 free apps in the Photography category of the US Google Play Store, in chart order, with developer, rating, installs, price and screenshots. Change the country, chart or category. Export to JSON, CSV or Excel.

```json
{
  "charts": [
    "top-free"
  ],
  "category": "PHOTOGRAPHY",
  "country": "us",
  "maxItems": 100
}
```

**Google Play keyword ranking tracker**: Where apps rank in Google Play search for your keywords: the top 30 apps per keyword with their position, rating, installs and category. Schedule it daily to watch rank changes. Replace the keywords and country.

```json
{
  "searchTerms": [
    "budget planner",
    "expense tracker"
  ],
  "country": "us",
  "maxItems": 30
}
```

## Output

One dataset item per result. Main fields: `title`, `developer`, `position`, `price`, `rating`, `installs`, `category`, `country`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `googleplay:<country>:<package id>` |
| `appId` | string | Package id of the app (the `id` in its Google Play link) |
| `title` | string | App title |
| `url` | string | Google Play link |
| `developer` | string | Developer name |
| `price` | number | Price in the currency of the country (0 = free) |
| `formattedPrice` | string | Price as Google Play shows it (paid apps) |
| `currency` | string | Currency code |
| `free` | boolean | True for a free app |
| `category` | string | Category name (in the chosen language) |
| `rating` | number | Average star rating (1-5) |
| `installs` | string | Install range as Google Play shows it |
| `installsMin` | integer | Lower bound of the install range |
| `contentRating` | string | Content rating |
| `hasInAppPurchases` | boolean | The app offers in-app purchases |
| `inAppPurchasePrice` | string | In-app purchase price range as shown |
| `description` | string | Full description as plain text |
| `icon` | string | Icon URL |
| `screenshots` | array | Screenshot URLs |
| `featureGraphic` | string | Feature graphic (banner) URL |
| `country` | string | Country the row was scraped for |
| `source` | string | Where the app came from: `search`, `chart`, `developer` or `app` |
| `searchTerm` | string | Search term (searches only) |
| `chart` | string | Chart (`top-free`, `top-paid`, `top-grossing`; charts only) |
| `categoryFilter` | string | Chart category id (charts only) |
| `language` | string | Language of the text |
| `position` | integer | Rank in the search, chart or developer list (1 = first) |
| `scrapedAt` | string | UTC time of scraping |
| `summary` | string | Add-on: short description (80 characters) |
| `installsMax` | integer | Add-on: upper bound of the install range |
| `ratingCount` | integer | Add-on: number of ratings |
| `reviewCount` | integer | Add-on: number of written reviews |
| `ratingHistogram` | object | Add-on: ratings per star `{"5": n, ... "1": n}` |
| `released` | string | Add-on: first release date (ISO) |
| `updated` | string | Add-on: last update date (ISO) |
| `version` | string | Add-on: current version (empty for apps whose version varies with device) |
| `requiresAndroid` | string | Add-on: minimum Android version |
| `recentChanges` | string | Add-on: what's new |
| `containsAds` | boolean | Add-on: the app contains ads |
| `developerId` | string | Add-on: numeric developer id |
| `developerUrl` | string | Add-on: developer page |
| `developerEmail` | string | Add-on: developer support email |
| `developerWebsite` | string | Add-on: developer website |
| `developerAddress` | string | Add-on: developer address |
| `privacyPolicyUrl` | string | Add-on: privacy policy link |
| `categoryId` | string | Add-on: category id |
| `headerImage` | string | Add-on: header image URL |
| `video` | string | Add-on: promo video link |
| `dataSafety` | array | Add-on: data safety summary as `{label, types}` (shared with third parties, collected, security practices) |

## Price

Pay per result: $0.10 per 1,000 apps on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $0.27 per 1,000. One app row enriched with its Google Play page data: rating count and histogram, version, release and update dates, what's new, minimum Android, developer contacts, privacy policy and data safety.

Store page, reviews and full documentation: [Google Play Apps Scraper](https://apify.com/carabain-digital/google-play-apps?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Google Play Apps Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/google-play-apps/)
