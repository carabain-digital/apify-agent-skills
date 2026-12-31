---
name: equibase-racing
description: "Scrape Equibase (equibase.com) thoroughbred racing: race cards with runners, jockeys, trainers, weights, morning line, pedigree, and results with finish order and payouts. By track and day, US, Canada and Puerto Rico. One item per runner. Runs the Apify Actor carabain-digital/equibase-racing. Use for tasks like: Today's thoroughbred race cards, all tracks; Yesterday's race results with payouts."
---

# Equibase Horse Racing Scraper

Scrape Equibase (equibase.com) thoroughbred racing: race cards with runners, jockeys, trainers, weights, morning line, pedigree, and results with finish order and payouts. By track and day, US, Canada and Puerto Rico. One item per runner.

Runs on Apify as the Actor [`carabain-digital/equibase-racing`](https://apify.com/carabain-digital/equibase-racing?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,000 runners with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~equibase-racing/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~equibase-racing/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"mode": "entries", "limit": 500}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/equibase-racing").call(run_input={'mode': 'entries', 'limit': 500})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/equibase-racing`.

## Input

| Field | Type | Description |
|---|---|---|
| `mode` | string | `entries` = the race card of each track and day (also for today and the next days; scratched horses are flagged). `results` = the official order of finish with win/place/show and exotic payouts. Values: `entries`, `results`. Default: `"entries"`. |
| `tracks` | string | Equibase track codes, comma-separated. Example: `CD, GP, SA` (Churchill Downs, Gulfstream Park, Santa Anita). Leave empty for every track that races on the day. Codes are on equibase.com (BEL Belmont, KEE Keeneland, DMR Del Mar, WO Woodbine ...). |
| `date_from` | string | First race day, `YYYY-MM-DD`. Example: `2026-11-28`. Empty = today for entries, yesterday for results. Results work back at least two months when you name the tracks; without track codes the day must be in Equibase's own day list (about the last month; entries: about 2 weeks around today). |
| `date_to` | string | Last race day, `YYYY-MM-DD` (max 31 days from the first). Empty = the same day as From date. Newest day first. |
| `limit` | integer | Stop after this many runners (one item per runner). A busy track day has 60 to 110. Example: `500`. Default: `100`. |

## Examples

**Today's thoroughbred race cards, all tracks**: Scrape today's race cards from every North American track on Equibase: runners with program number, post position, jockey, trainer, weight, morning line, age, sex, pedigree and scratches. Export to JSON, CSV or Excel.

```json
{
  "mode": "entries",
  "limit": 500
}
```

**Yesterday's race results with payouts**: Scrape yesterday's results from every North American track on Equibase: official finish order, win/place/show payouts, exotic payoffs (exacta, trifecta, superfecta), winning time and track condition. Export to JSON, CSV or Excel.

```json
{
  "mode": "results",
  "limit": 1000
}
```

## Output

One dataset item per result. Main fields: `race_date`, `track_code`, `race_number`, `type`, `program_number`, `horse`, `finish_position`, `jockey`, `trainer`, `morning_line`, `win_payout`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable item ID: `equibase:entry:<track>-<YYYYMMDD>-<race>-<program number>` or `equibase:result:...` |
| `source` | string | equibase |
| `type` | string | entry (race card) or result |
| `track_code` | string | Equibase track code, e.g. CD (Churchill Downs), GP, SA, BEL |
| `track` | string | Track name |
| `country` | string | Track country code as Equibase writes it: USA, CAN, PR |
| `race_date` | string | Race day, YYYY-MM-DD |
| `race_number` | integer | Race number on the card |
| `race_type` | string | Race type, e.g. Maiden Special Weight, Claiming, Allowance, Stakes |
| `purse` | number | Purse in USD |
| `distance` | string | Distance as Equibase abbreviates it, e.g. `6 F` (furlongs), `1 1/16 Ms` (miles), `1 M` |
| `surface` | string | Dirt, Turf, Inner turf, All Weather Track |
| `post_time` | string | Entries: post time, e.g. `1:00 PM ET` |
| `conditions` | string | Entries: the race conditions text (age, sex, weights, claiming price) |
| `track_condition` | string | Results: Fast, Good, Muddy, Sloppy, Firm, Yielding ... |
| `off_time` | string | Results: time the field was sent off, track-local |
| `winning_time` | string | Results: the winner's time, e.g. 1:45.04 |
| `restrictions` | string | Results: sex and age restriction, e.g. `Fillies, Two Year Old` |
| `scratched` | boolean | Entries: true for a horse scratched from the race (it has no program number) |
| `program_number` | string | Program (saddle cloth) number, e.g. 1 or 1A for an entry |
| `post_position` | string | Entries: post position (gate) |
| `horse` | string | Horse name |
| `horse_id` | string | Equibase horse reference number |
| `horse_url` | string | Horse profile on equibase.com |
| `bred_in` | string | Entries: state or country code where the horse was bred, e.g. KY |
| `sire` | string | Sire (father); in results only the winner's |
| `dam` | string | Entries: dam (mother) |
| `damsire` | string | Entries: dam's sire |
| `age` | integer | Entries: age in years |
| `sex` | string | Entries: C colt, F filly, G gelding, H horse, M mare, R ridgling |
| `medication` | string | Entries: medication code, e.g. L (Lasix) |
| `jockey` | string | Jockey (results: top 3 finishers only; entries: abbreviated, e.g. `J Alvarado`) |
| `jockey_id` | string | Equibase jockey ID |
| `trainer` | string | Entries: trainer |
| `trainer_id` | string | Entries: Equibase trainer ID |
| `weight` | number | Entries: weight carried, lbs |
| `morning_line` | string | Entries: morning line odds, e.g. 5/2 |
| `claiming_price` | number | Entries: claiming price in USD for claiming races |
| `finish_position` | integer | Results: official order of finish, 1 = winner |
| `win_payout` | number | Results: $2 win payout (the winner only) |
| `place_payout` | number | Results: $2 place payout (first and second) |
| `show_payout` | number | Results: $2 show payout (first, second and third) |
| `win_odds` | number | Results: the winner's final odds to 1, from the win payout (payout / 2 - 1) |
| `exotic_payouts` | array | Results: exotic wagers of the race `[{wager, winning_numbers, payoff}]` (exacta, trifecta, superfecta, daily double ...) |
| `winning_breeder` | string | Results: the winner's breeder (on the winner's row) |
| `winning_owner` | string | Results: the winner's owner (on the winner's row) |
| `winning_trainer` | string | Results: the winner's trainer (on the winner's row) |
| `winning_sire` | string | Results: the winner's sire (on the winner's row) |
| `scraped_at` | string | When this item was scraped, UTC ISO 8601 |

## Price

Pay per result: $1.00 per 1,000 runners on the Apify Free plan, less on paid plans, plus $0.025 per run start per GB of memory ($0.10 on the Free plan). No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Equibase Horse Racing Scraper](https://apify.com/carabain-digital/equibase-racing?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Equibase Horse Racing Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/equibase-racing/)
