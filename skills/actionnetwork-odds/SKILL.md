---
name: actionnetwork-odds
description: "US sportsbook odds from Action Network: moneyline, spread, totals and team totals per book (DraftKings, FanDuel, BetMGM, Caesars, bet365) plus public betting % (tickets, money) and opening lines, for NBA, NFL, NHL, MLB, NCAA. Runs the Apify Actor carabain-digital/actionnetwork-odds. Use for tasks like: NBA odds with public betting %, today; NFL odds this week: DraftKings and FanDuel."
---

# Action Network Odds Scraper

US sportsbook odds from Action Network: moneyline, spread, totals and team totals per book (DraftKings, FanDuel, BetMGM, Caesars, bet365) plus public betting % (tickets, money) and opening lines, for NBA, NFL, NHL, MLB, NCAA.

Runs on Apify as the Actor [`carabain-digital/actionnetwork-odds`](https://apify.com/carabain-digital/actionnetwork-odds?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 1,858 odds rows with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~actionnetwork-odds/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~actionnetwork-odds/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"leagues": ["nba"], "markets": "main", "days": 1}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/actionnetwork-odds").call(run_input={'leagues': ['nba'], 'markets': 'main', 'days': 1})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/actionnetwork-odds`.

## Input

| Field | Type | Description |
|---|---|---|
| `leagues` | array | Leagues to collect. Example: `nba` and `nfl`. A league with no games on the chosen days returns nothing. Default: `["nba"]`. |
| `bookmakers` | array | One row per game, market and sportsbook, so each extra book adds rows. `consensus` is Action Network's own line with the public betting percentages; `open` returns the opening lines as rows. Example: `draftkings` and `fanduel`. Default: `["consensus", "draftkings", "fanduel", "betmgm", "caesars", "bet365"]`. |
| `markets` | string | `main` returns moneyline, point spread and game total; `all` also returns the team totals. Values: `main`, `all`. Default: `"main"`. |
| `date` | string | First game day (US Eastern) as `YYYY-MM-DD`. Example: `2026-12-05`. Leave empty for today. |
| `days` | integer | How many game days to collect, starting at the first day. Example: `7` for a week of games. Default: `1`. |
| `include_live` | boolean | Also return games that have started (in-play lines, `is_live: true`). Switch off for pre-game lines only. Default: `true`. |
| `limit` | integer | Stop after this many rows (dataset items). Example: `500`. Leave empty for all. |

## Examples

**NBA odds with public betting %, today**: Moneyline, spread and total of today's NBA games at Action Network's consensus, DraftKings, FanDuel, BetMGM, Caesars and bet365, with the share of tickets and money on each side and the opening line. Export to JSON, CSV or Excel.

```json
{
  "leagues": [
    "nba"
  ],
  "markets": "main",
  "days": 1
}
```

**NFL odds this week: DraftKings and FanDuel**: Moneyline, point spread and total for every NFL game in the next 7 days at DraftKings and FanDuel, plus Action Network's consensus with public betting percentages and the opening lines for line-movement tracking.

```json
{
  "leagues": [
    "nfl"
  ],
  "bookmakers": [
    "consensus",
    "draftkings",
    "fanduel"
  ],
  "markets": "main",
  "days": 7
}
```

## Output

One dataset item per result. Main fields: `event_name`, `league`, `start_time`, `bookmaker`, `market`, `line`, `outcomes`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID, `<source>:<game id>:<market>:<bookmaker key>` |
| `bookmaker` | string | Sportsbook the line belongs to (`Consensus`, `Opening line`, `DraftKings`, `FanDuel`, ...) |
| `source` | string | Short bookmaker key, the id prefix |
| `platform` | string | Data platform (`actionnetwork`) |
| `sport` | string | Sport, canonical key (`football`, `tennis`, `ice_hockey`, ...) |
| `country` | string | Country |
| `league` | string | League |
| `event_id` | string | Action Network game id |
| `event_name` | string | `Away @ Home` |
| `home_team` | string | Home team or first player |
| `away_team` | string | Away team or second player |
| `start_time` | string | Kick-off, UTC ISO 8601 |
| `is_live` | boolean | True when the game has started (in-play lines) |
| `event_url` | string | League odds page on actionnetwork.com |
| `market_id` | string | `moneyline`, `spread`, `total` or `team_total:<team id>` |
| `market` | string | Market name |
| `market_type` | string | `moneyline`, `handicap` (point spread), `over_under` (game total) or `team_total` |
| `line` | number | Home spread, game total or team total; null for moneylines |
| `outcomes` | array | Two outcomes (`home`/`away` or `over`/`under`): `name`, `side`, `odds` (decimal), `odds_american`, `line`, `tickets_pct` and `money_pct` (public betting: share of bets and of money, percent), `open_line` and `open_odds_american` (opening line) |
| `scraped_at` | string | When the run collected the odds, UTC ISO 8601 |
| `num_bets` | integer | Number of bets Action Network users tracked on the game |

## Price

Pay per result: $2.69 per 1,000 odds rows on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Action Network Odds Scraper](https://apify.com/carabain-digital/actionnetwork-odds?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Action Network Odds Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/actionnetwork-odds/)
