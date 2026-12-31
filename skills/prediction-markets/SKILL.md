---
name: prediction-markets
description: "Scrape live odds from Kalshi and Polymarket: yes/no probabilities, last price, bid/ask, volume, 24h volume, liquidity, open interest, end date and rules. Search, categories, event links. No login, no API key. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/prediction-markets. Use for tasks like: Bitcoin prediction market odds; Most traded politics prediction markets; Fed rate decision odds on both platforms."
---

# Prediction Market Odds: Kalshi & Polymarket

Scrape live odds from Kalshi and Polymarket: yes/no probabilities, last price, bid/ask, volume, 24h volume, liquidity, open interest, end date and rules. Search, categories, event links. No login, no API key. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/prediction-markets`](https://apify.com/carabain-digital/prediction-markets?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,555 markets with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~prediction-markets/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~prediction-markets/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"platforms": ["kalshi", "polymarket"], "searchTerms": ["bitcoin"], "status": "open", "maxItems": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/prediction-markets").call(run_input={'platforms': ['kalshi', 'polymarket'], 'searchTerms': ['bitcoin'], 'status': 'open', 'maxItems': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/prediction-markets`.

## Input

| Field | Type | Description |
|---|---|---|
| `platforms` | array | Which prediction markets to read. Both by default; they share the row limit, and when one has fewer matches the other fills the rest. Default: `["kalshi", "polymarket"]`. |
| `searchTerms` | array | Keywords, one per line (or comma separated). A market matches when every word of a term starts a word in its event or market title. Examples: `bitcoin`, `fed rate`, `world cup`. Empty reads the most traded markets. |
| `categories` | array | Kalshi categories (`Politics`, `Economics`, `Sports`, `Financials`, `Crypto`, ...) and Polymarket tags (`politics`, `crypto`, `sports`, `economy`, ...), one per line. Empty for all. |
| `urls` | array | Links to read directly, one per line, every market of the event whatever its status. Examples: `https://polymarket.com/event/fed-decision-in-december-20260729232808632`, `https://kalshi.com/markets/kxfed/fed-meeting/kxfed-26dec`, a Kalshi series like `https://kalshi.com/markets/kxfed`, or a bare Kalshi ticker `KXFED-26DEC`. |
| `status` | string | Which markets searches and categories return. Links ignore this. `closed` stops after the first matches found (history is huge), so use search terms. Values: `open`, `closed`, `all`. Default: `"open"`. |
| `sortBy` | string | Order of searches and categories without keywords. Keyword searches on Polymarket come in the site's relevance order. Values: `volume24h`, `volume`, `newest`. Default: `"volume24h"`. |
| `maxItems` | integer | Total number of markets (rows) returned, shared by the platforms. Example: `500`. Default: `100`. |

## Examples

**Bitcoin prediction market odds**: Live Kalshi and Polymarket odds on Bitcoin: price targets, ETF and regulation markets with yes/no probabilities, volume and end dates. Replace the keywords with your own topic. Export to JSON, CSV or Excel.

```json
{
  "platforms": [
    "kalshi",
    "polymarket"
  ],
  "searchTerms": [
    "bitcoin"
  ],
  "status": "open",
  "maxItems": 100
}
```

**Most traded politics prediction markets**: The most traded open political markets on Kalshi and Polymarket by 24 h volume, with yes/no probabilities, volume and close dates. Swap the category for Economics, Crypto or Sports. Export to JSON, CSV or Excel.

```json
{
  "platforms": [
    "kalshi",
    "polymarket"
  ],
  "categories": [
    "Politics"
  ],
  "sortBy": "volume24h",
  "maxItems": 200
}
```

**Fed rate decision odds on both platforms**: Every market of the Fed December decision on Polymarket and Kalshi side by side, with yes/no probabilities, volume and bid/ask. Paste any event link to track another event. Export to JSON, CSV or Excel.

```json
{
  "urls": [
    "https://polymarket.com/event/fed-decision-in-december-20260729232808632",
    "https://kalshi.com/markets/kxfed/fed-meeting/kxfed-26dec"
  ]
}
```

## Output

One dataset item per result. Main fields: `platform`, `event_title`, `market_title`, `yes_price`, `no_price`, `volume_24h`, `volume`, `end_time`, `status`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `kalshi:<market ticker>` or `polymarket:<market id>` |
| `platform` | string | `kalshi` or `polymarket` |
| `event_id` | string | Event ticker (Kalshi) or event id (Polymarket) |
| `event_title` | string | Title of the event the market belongs to |
| `market_id` | string | Market ticker (Kalshi) or market id (Polymarket) |
| `market_title` | string | The market's question |
| `outcome_label` | string | Short name of what this market is about within its event (candidate, bracket, team) |
| `outcomes` | array | Every outcome with its price as a probability 0-1: `[{name, price}]` |
| `yes_price` | number | Probability of the first outcome (Yes), 0-1. Kalshi: midpoint of best bid and ask (last trade when a side is empty; 1 or 0 once settled). Polymarket: the market price |
| `no_price` | number | Probability of No, 0-1 (`1 - yes_price`; Polymarket: second outcome of a two-outcome market, null otherwise) |
| `last_price` | number | Price of the last trade, 0-1 |
| `best_bid` | number | Best bid for Yes, 0-1 |
| `best_ask` | number | Best ask for Yes, 0-1 |
| `spread` | number | Best ask minus best bid |
| `price_change_24h` | number | Change of the price over the last 24 hours (probability points) |
| `volume` | number | Total traded volume. Kalshi: contracts ($1 each at settlement); Polymarket: USD (see `volume_unit`) |
| `volume_24h` | number | Traded volume over the last 24 hours, same unit as `volume` |
| `volume_unit` | string | `contracts` (Kalshi) or `usd` (Polymarket) |
| `liquidity` | number | Order-book liquidity in USD (Polymarket only; Kalshi does not publish it) |
| `open_interest` | number | Open interest in contracts (Kalshi only) |
| `start_time` | string | When trading opened, UTC ISO 8601 |
| `end_time` | string | When trading closes or the market ends, UTC ISO 8601 |
| `status` | string | `open`, `closed` (trading ended, not yet settled), `settled` or `unopened` |
| `result` | string | Settled outcome (`yes`, `no`, or the winning outcome's name); null until settled |
| `category` | string | Kalshi category, or the first Polymarket tag |
| `tags` | array | Polymarket tags of the event (empty on Kalshi) |
| `url` | string | Link to the market's page (Kalshi: its series page) |
| `description` | string | Resolution rules |
| `event_volume` | number | Polymarket: volume of the whole event in USD |
| `event_volume_24h` | number | Polymarket: 24 h volume of the whole event in USD |
| `event_liquidity` | number | Polymarket: liquidity of the whole event in USD |
| `event_open_interest` | number | Polymarket: open interest of the whole event in USD |
| `platform_data` | object | Platform-specific fields: Kalshi series ticker, strike, bid/ask sizes, secondary rules; Polymarket slugs, condition id, CLOB token ids, negRisk, tick size, weekly/monthly volume |
| `source` | string | How the row was found: `search`, `browse` or `url` |
| `input` | string | The search term, category or URL that produced the row |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.90 per 1,000 markets on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Prediction Market Odds: Kalshi & Polymarket](https://apify.com/carabain-digital/prediction-markets?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Prediction Market Odds: Kalshi & Polymarket on data.carabaindigital.com](https://data.carabaindigital.com/actors/prediction-markets/)
