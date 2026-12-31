---
name: skool-communities
description: "Find Skool communities (skool.com): name, description, price, members, rating, reviews and URL. Search by keyword, category, price, language and access. Optional full details: owner, bio, links, courses, posts and tiers. No login needed. Export to JSON, CSV or Excel. Runs the Apify Actor carabain-digital/skool-communities. Use for tasks like: AI communities on Skool; Paid trading communities on Skool with owners."
---

# Skool Communities Scraper

Find Skool communities (skool.com): name, description, price, members, rating, reviews and URL. Search by keyword, category, price, language and access. Optional full details: owner, bio, links, courses, posts and tiers. No login needed. Export to JSON, CSV or Excel.

Runs on Apify as the Actor [`carabain-digital/skool-communities`](https://apify.com/carabain-digital/skool-communities?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,555 communitys with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~skool-communities/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~skool-communities/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keyword": "ai", "limit": 100, "min_members": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/skool-communities").call(run_input={'keyword': 'ai', 'limit': 100, 'min_members': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/skool-communities`.

## Input

| Field | Type | Description |
|---|---|---|
| `keyword` | string | Search text. Example: `claude code` or `real estate`. Leave empty to browse all communities. |
| `category` | string | Only communities of this Skool category. Example: `ai_automation`. Empty means all. Values: `ai_automation`, `ai_video`, `side_hustles`, `ads__marketing`, `ecom`, `youtube__social`, `trading`, `business`, `health__fitness`, `peptides`, `credit_repair__funding`, `sales`, `sports`, `real_estate`, `self_improvement`, `spirituality`, `faith`, `arts__crafts`, `home_service__trades`, `job_search__careers`, `education__test_prep`, `fashion__beauty`, `relationships`, `languages`, `music`, `gaming`, `personal_finance`, `pets__animals`, `parenting`, `travel`, `nature__outdoors`. |
| `price` | string | Free, paid or paid with a free trial. Values: `any`, `free`, `paid`, `free-trial`. Default: `"any"`. |
| `access` | string | Public or private communities. Values: `any`, `public`, `private`. Default: `"any"`. |
| `language` | string | Community language. Example: `german`. Values: `all`, `english`, `german`, `spanish`, `french`, `chinese`, `italian`, `dutch`, `vietnamese`, `arabic`, `hebrew`, `danish`, `romanian`, `turkish`, `polish`, `czech`, `hungarian`, `swedish`, `portuguese`, `bulgarian`, `norwegian`, `finnish`, `croatian`, `latvian`, `slovak`, `serbian`, `mongolian`, `haitian`, `thai`, `slovenian`, `russian`, `lithuanian`, `amharic`, `malay`, `estonian`, `greek`, `ukrainian`, `swahili`, `japanese`, `filipino`, `persian`, `welsh`, `korean`, `cantonese`, `indonesian`, `latin`, `bengali`, `catalan`, `hindi`. Default: `"all"`. |
| `sort` | string | Trending or Top. Skool ignores the sort when you give a keyword. Values: `trending`, `top`. Default: `"trending"`. |
| `min_members` | integer | Skip communities with fewer members. Example: `100`. |
| `community_urls` | array | Look up these communities instead of searching. Example: `https://www.skool.com/claudecodeclub`. Every result then has the full details. |
| `limit` | integer | Stop after this many communities. Example: `500`. Skool shows at most 1,000 results per search; without a keyword or category a bigger limit repeats the search per category. Default: `100`. |
| `includeDetails` | boolean | Open every community's About page for the owner (name, bio, links), landing text, courses, posts, online members, category and tiers. Adds $1 per 1,000 enriched communities. Default: `false`. |

## Examples

**AI communities on Skool**: The top 100 Skool communities about AI and Claude with price, member count, rating and link.

```json
{
  "keyword": "ai",
  "limit": 100,
  "min_members": 100
}
```

**Paid trading communities on Skool with owners**: Paid communities in the Trading category with owner name, bio and social links, for lead lists and market research.

```json
{
  "category": "trading",
  "price": "paid",
  "limit": 100,
  "includeDetails": true
}
```

## Output

One dataset item per result. Main fields: `updated_at`, `title`, `category`, `members`, `price`, `price_interval`, `rating`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable community id, `skool:<Skool group id>` |
| `source` | string | Short site name |
| `url` | string | Community page on Skool |
| `name` | string | URL slug of the community |
| `title` | string | Community name |
| `description` | string | Short description shown in discovery |
| `category` | string | Skool category (set when you filter by category, or with full details) |
| `is_free` | boolean | True when joining costs nothing |
| `price` | number | Price per interval in the currency's main unit (0 for free communities) |
| `price_currency` | string | ISO 4217 currency, e.g. USD |
| `price_interval` | string | month or year; null for free communities |
| `price_annual` | number | Yearly price when the community also sells an annual plan |
| `members` | number | Total members |
| `rating` | number | Average review rating (1-5) |
| `review_count` | number | Number of reviews |
| `membership_model` | number | Skool's internal membership model code |
| `logo_url` | string | Logo image |
| `cover_url` | string | Cover image |
| `created_at` | string | When the community was created, ISO 8601 |
| `updated_at` | string | Last update of the community record, ISO 8601 |
| `owner_name` | string | Owner's name (full details) |
| `owner_handle` | string | Owner's Skool handle (full details) |
| `owner_url` | string | Owner's public Skool profile (full details) |
| `owner_bio` | string | Owner's public bio (full details) |
| `owner_location` | string | Owner's public location (full details) |
| `owner_links` | object | Owner's public links by network: website, youtube, instagram, ... (full details) |
| `landing_description` | string | Landing page text of the community (full details) |
| `num_courses` | number | Courses in the classroom (full details) |
| `num_modules` | number | Lessons/modules in the classroom (full details) |
| `num_posts` | number | Posts in the community (full details) |
| `num_admins` | number | Admins and moderators (full details) |
| `online_members` | number | Members online when scraped (full details) |
| `is_private` | boolean | Community content is private to members (full details) |
| `tiers` | array | Membership tiers with their benefits (full details; empty for single-price communities) |
| `scraped_at` | string | When the community was scraped, ISO 8601 UTC |

## Price

Pay per result: $0.90 per 1,000 communitys on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $1.00 per 1,000. Opens each community's About page: owner (name, bio, links), landing text, category, courses, posts, online members and membership tiers.

Store page, reviews and full documentation: [Skool Communities Scraper](https://apify.com/carabain-digital/skool-communities?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Skool Communities Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/skool-communities/)
