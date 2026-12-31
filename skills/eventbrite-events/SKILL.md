---
name: eventbrite-events
description: "Scrape Eventbrite events for any city, keyword, category or date: name, start and end time, venue address and coordinates, organizer, ticket price range and free flag, ticket link, image, tags. Online events too. Whole cities past Eventbrite's 1,000 limit. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/eventbrite-events. Use for tasks like: Events this weekend in New York; Free music events in London."
---

# Eventbrite Events Scraper

Scrape Eventbrite events for any city, keyword, category or date: name, start and end time, venue address and coordinates, organizer, ticket price range and free flag, ticket link, image, tags. Online events too. Whole cities past Eventbrite's 1,000 limit. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/eventbrite-events`](https://apify.com/carabain-digital/eventbrite-events?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,617 events with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~eventbrite-events/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~eventbrite-events/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"location": "New York, NY", "date": "this-weekend", "limit": 200}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/eventbrite-events").call(run_input={'location': 'New York, NY', 'date': 'this-weekend', 'limit': 200})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/eventbrite-events`.

## Input

| Field | Type | Description |
|---|---|---|
| `location` | string | Cities to search, comma-separated, written the way Eventbrite does: `City, ST` for the US (`Austin, TX`), `City, Country` elsewhere (`Paris, France`) or just a well-known city (`London`, `Berlin`). Each is resolved by Eventbrite itself; a place it does not know fails the run when nothing else delivers. Leave empty with Search URLs or Online events only. Example: `New York, NY, London`. |
| `start_urls` | array | Optional. Eventbrite search result pages copied from the browser (`https://www.eventbrite.com/d/ny--new-york/free--music--events--this-weekend/`, with their filters and keyword) and single event pages (`https://www.eventbrite.com/e/...-tickets-1234567890`). Browse pages (`/b/...`) are no searches: use the `/d/` URL. Example: `https://www.eventbrite.com/d/tx--austin/jazz/`. Format: `[{"url": "https://..."}]`. |
| `keyword` | string | Only events matching this search text (name, description, tags), for the Locations. Example: `jazz`. |
| `category` | string | Eventbrite's top-level category, for the Locations. Example: `music`. Values: `any`, `music`, `business`, `food-and-drink`, `community`, `arts`, `film-and-media`, `sports-and-fitness`, `health`, `science-and-tech`, `travel-and-outdoor`, `charity-and-causes`, `spirituality`, `family-and-education`, `government`, `fashion`, `home-and-lifestyle`, `auto-boat-and-air`, `hobbies`, `school-activities`, `other`. Default: `"any"`. |
| `date` | string | A relative date window, for the Locations. Use Start date and End date for exact days. Example: `this-weekend`. Values: `any`, `today`, `tomorrow`, `this-week`, `this-weekend`, `next-week`, `this-month`, `next-month`. Default: `"any"`. |
| `start_date` | string | First day, `YYYY-MM-DD`. With only a start date the window is a year. Example: `2026-12-20`. |
| `end_date` | string | Last day, `YYYY-MM-DD`. Without a start date the window starts today. Example: `2026-12-31`. |
| `free_only` | boolean | Only events with free tickets, for the Locations. Default: `false`. |
| `online_only` | boolean | Search Eventbrite's online events (worldwide) instead of the Locations; keyword, category, date and free filters apply. Default: `false`. |
| `limit` | integer | Stop after this many events in total, over all locations and URLs. Eventbrite shows at most 1,000 events per search; above that the Actor cuts the search into date windows (the next 12 months, or your Start and End date) so a whole city can be pulled. Example: `500`. Default: `100`. |

## Examples

**Events this weekend in New York**: The Eventbrite events happening this weekend in New York, NY with name, start and end time, venue address, coordinates, organizer, ticket price range and ticket link. Change the city, add a keyword or category, or raise the limit to pull the whole weekend. Export to JSON, CSV or Excel.

```json
{
  "location": "New York, NY",
  "date": "this-weekend",
  "limit": 200
}
```

**Free music events in London**: Free music events in London from Eventbrite with date and time, venue, address, organizer and registration link. Change the city, the category or the dates, or add a keyword such as jazz. Export to JSON, CSV or Excel.

```json
{
  "location": "London",
  "category": "music",
  "free_only": true,
  "limit": 200
}
```

## Output

One dataset item per result. Main fields: `name`, `start`, `venue_name`, `city`, `is_online`, `is_free`, `price_min`, `price_max`, `currency`, `organizer_name`, `category`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `eventbrite:<event id>` |
| `event_id` | string | Eventbrite event ID |
| `url` | string | Event page on Eventbrite |
| `name` | string | Event title |
| `summary` | string | Short description from the organizer (Eventbrite's search shows the summary, not the full text) |
| `start` | string | Start, local time at the event, `YYYY-MM-DDTHH:MM` |
| `end` | string | End, local time at the event |
| `start_date` | string | Start date, `YYYY-MM-DD` |
| `start_time` | string | Start time, `HH:MM`, local |
| `end_date` | string | End date |
| `end_time` | string | End time, local |
| `timezone` | string | IANA time zone of the event |
| `is_online` | boolean | True for an online event (no venue) |
| `is_cancelled` | boolean | True when the event is cancelled, null when Eventbrite does not say |
| `venue_name` | string | Venue name (empty for online events) |
| `address` | string | Full venue address as Eventbrite shows it |
| `street` | string | Street address |
| `city` | string | City |
| `region` | string | State or region |
| `postal_code` | string | Postal code |
| `country` | string | Country code |
| `latitude` | number | Venue latitude |
| `longitude` | number | Venue longitude |
| `organizer_id` | string | Eventbrite organizer ID |
| `organizer_name` | string | Organizer name |
| `organizer_url` | string | Organizer page on Eventbrite |
| `organizer_followers` | integer | Number of followers of the organizer |
| `is_free` | boolean | True when the tickets are free (every ticket costs 0) |
| `price_min` | number | Cheapest ticket price in `currency` |
| `price_max` | number | Most expensive ticket price |
| `currency` | string | Ticket currency code |
| `is_sold_out` | boolean | True when no tickets are left |
| `sales_status` | string | `on_sale`, `sales_ended`, `not_yet_on_sale`, ... |
| `tickets_url` | string | Link to buy or register |
| `image` | string | Event image |
| `category` | string | Eventbrite category |
| `subcategory` | string | Eventbrite subcategory |
| `format` | string | Event format (Concert, Seminar, Party, ...) |
| `tags` | array | Tags the organizer added |
| `language` | string | Event language |
| `published_at` | string | When the organizer published the event, UTC ISO 8601 |
| `query` | string | The location or URL this row came from |
| `rank` | integer | Position within its search (1 = first, Eventbrite's own order) |
| `source` | string | Always `eventbrite` |
| `scraped_at` | string | When the row was scraped, UTC ISO 8601 |

## Price

Pay per result: $0.89 per 1,000 events on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Eventbrite Events Scraper](https://apify.com/carabain-digital/eventbrite-events?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Eventbrite Events Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/eventbrite-events/)
