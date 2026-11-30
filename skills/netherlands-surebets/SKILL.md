---
name: netherlands-surebets
description: "Surebets (arbitrage bets) across 19 Dutch bookmakers: Unibet, TOTO, BetCity, 888, Circus, VBET, TonyBet, LeoVegas, BetMGM, 711 and more. Each row is one guaranteed-profit bet with the best odds, stakes and links. Runs the Apify Actor carabain-digital/netherlands-surebets. Use for tasks like: Surebets in football, tennis and basketball, next 48 hours; Surebets in top football leagues, every market."
---

# Netherlands Surebets Finder

Surebets (arbitrage bets) across 19 Dutch bookmakers: Unibet, TOTO, BetCity, 888, Circus, VBET, TonyBet, LeoVegas, BetMGM, 711 and more. Each row is one guaranteed-profit bet with the best odds, stakes and links.

Runs on Apify as the Actor [`carabain-digital/netherlands-surebets`](https://apify.com/carabain-digital/netherlands-surebets?fpr=4ijnom), billed per result to the user's own Apify account.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 1,000 surebets with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~netherlands-surebets/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~netherlands-surebets/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"sports": ["football", "tennis", "basketball"], "hours_ahead": 48}'
```

Python (`pip install apify-client`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/netherlands-surebets").call(run_input={'sports': ['football', 'tennis', 'basketball'], 'hours_ahead': 48})
items = client.dataset(run["defaultDatasetId"]).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?actors=carabain-digital/netherlands-surebets`.

## Input

| Field | Type | Description |
|---|---|---|
| `sports` | array | Sports to scan. Each bookmaker is asked only for the sports it offers. More sports = more surebets, and a longer run. Default: `["football"]`. |
| `bookmakers` | array | Dutch (KSA-licensed) bookmakers to compare. Default: 17 of the 19. ComeOn runs on 888's platform with the same prices, and One Casino refuses Apify's servers so it needs the residential proxy (slower); add them if you want them. Leave out the bookmakers you have no account with. Default: `["unibet", "seven-eleven", "betcity", "bingoal", "betnation", "leovegas", "betmgm", "oranjepalace", "jacks", "hommerson", "888", "vbet", "tonybet", "circus", "zebet", "toto", "starcasino"]`. |
| `leagues` | array | Only events whose league, country or tour contains one of these texts (case and accents ignored), as the bookmakers name them in Dutch. Examples: `Eredivisie`, `Premier League`, `NBA`, `ATP`. Leave empty for every league. |
| `markets` | string | `main` compares the markets the bookmakers show in their match lists: one fast request per sport. `all` also compares every handicap, Asian line, total and both teams to score, but fetches every event on every bookmaker: combine it with a league filter. Values: `main`, `all`. Default: `"main"`. |
| `min_profit_pct` | number | Only surebets that return at least this much, in percent of the total stake. Example: `1`. Default: `0`. |
| `max_profit_pct` | number | Skip surebets above this profit. A very high profit usually means a pricing error that the bookmaker will void, or two different events or markets. Default 10. Default: `10`. |
| `bankroll` | number | The total amount to split over the legs of each surebet. Every leg's `stake` and `payout` is computed for this total. Default: `100`. |
| `include_live` | boolean | Also compare matches that have started. Live odds change within seconds, so a live surebet is often gone before you can place it. Off by default. Default: `false`. |
| `hours_ahead` | integer | Skip matches that start later than this many hours from now. Default 48. Default: `48`. |
| `limit` | integer | Return at most this many surebets (the most profitable first). Leave empty for all. |

## Examples

**Surebets in football, tennis and basketball, next 48 hours**: Every surebet across 19 Dutch bookmakers in football, tennis and basketball matches of the next 48 hours: the best odds per outcome, the bookmaker for each leg, stakes for a 100 total and the guaranteed profit. Export to JSON, CSV or Excel, or schedule it.

```json
{
  "sports": [
    "football",
    "tennis",
    "basketball"
  ],
  "hours_ahead": 48
}
```

**Surebets in top football leagues, every market**: Surebets on every market (1X2, totals, handicaps, Asian lines, both teams to score) of the Eredivisie, Premier League, Bundesliga, LaLiga and Serie A matches, compared across 19 Dutch bookmakers, with stakes and guaranteed profit. Export to JSON, CSV or Excel.

```json
{
  "sports": [
    "football"
  ],
  "leagues": [
    "Eredivisie",
    "Premier League",
    "Bundesliga",
    "LaLiga",
    "Serie A"
  ],
  "markets": "all"
}
```

## Output

One dataset item per result. Main fields: `event_name`, `start_time`, `market_type`, `line`, `profit_pct`, `legs`, `bookmakers_compared`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable id: sport, kick-off, teams, market type, line and scope; the same surebet keeps its id across runs |
| `sport` | string | Sport, canonical key (`football`, `tennis`, `basketball`, ...) |
| `league` | string | League as the first matched bookmaker names it |
| `event_name` | string | Home - away |
| `home_team` | string | Home team or first player |
| `away_team` | string | Away team or second player |
| `start_time` | string | Kick-off, UTC ISO 8601 |
| `is_live` | boolean | True when the match has started on any matched bookmaker |
| `market_type` | string | `match_result` (1X2), `moneyline` (2-way winner), `draw_no_bet`, `over_under`, `handicap` (2- or 3-way), `asian_handicap` or `both_teams_to_score` |
| `line` | number | The total for over/under, the home side's handicap for handicaps; null otherwise |
| `includes_overtime` | boolean | Sports with overtime (ice hockey, basketball, ...): true when the market includes overtime, false for regular time only; null in other sports |
| `profit_pct` | number | Guaranteed profit in percent of the total stake, if every leg is placed at these odds |
| `implied_probability_sum` | number | Sum of 1 / odds over the legs; below 1 is a surebet |
| `bankroll` | number | Total stake split over the legs (input `bankroll`) |
| `guaranteed_return` | number | What the bet returns whichever outcome wins (lowest leg payout after rounding the stakes) |
| `bookmakers_compared` | integer | How many bookmakers offered this market for this match |
| `legs` | array | One leg per outcome: `side`, `bookmaker`, `odds`, `stake`, `payout`, the bookmaker's own `market` and `outcome` names, `line`, `event_name`, `event_url`, `scraped_at` |
| `scraped_at` | string | When the newest leg's odds were collected, UTC ISO 8601 |

## Price

Pay per result: $5.00 per 1,000 surebets on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Netherlands Surebets Finder](https://apify.com/carabain-digital/netherlands-surebets?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Netherlands Surebets Finder on data.carabaindigital.com](https://data.carabaindigital.com/actors/netherlands-surebets/)
