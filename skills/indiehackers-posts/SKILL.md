---
name: indiehackers-posts
description: "Scrape Indie Hackers: community posts (title, author, upvotes, comments, date, full text), the product directory (revenue per month, founders, business model) and founder interviews with MRR. Newest and top feeds, keyword and revenue filters. Export to JSON, CSV or Excel. Runs the Apify Actor carabain-digital/indiehackers-posts. Use for tasks like: Indie Hackers products with revenue; Top Indie Hackers posts of the month."
---

# Indie Hackers Scraper

Scrape Indie Hackers: community posts (title, author, upvotes, comments, date, full text), the product directory (revenue per month, founders, business model) and founder interviews with MRR. Newest and top feeds, keyword and revenue filters. Export to JSON, CSV or Excel.

Runs on Apify as the Actor [`carabain-digital/indiehackers-posts`](https://apify.com/carabain-digital/indiehackers-posts?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 12,500 indie hackers items with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~indiehackers-posts/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~indiehackers-posts/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"mode": "products", "min_revenue": 10000, "limit": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/indiehackers-posts").call(run_input={'mode': 'products', 'min_revenue': 10000, 'limit': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/indiehackers-posts`.

## Input

| Field | Type | Description |
|---|---|---|
| `mode` | string | `posts` = discussion posts (title, author, upvotes, comments, date). `products` = products with revenue per month, founders and business model. `interviews` = the ~900 founder interviews with their MRR. Example: `products`. Values: `posts`, `products`, `interviews`. Default: `"posts"`. |
| `feed` | string | Which list to read in `posts` mode. Indie Hackers serves about 200 posts per list (10 pages). Use a top feed with a period to reach older posts. Example: `top-month`. Values: `newest`, `top-week`, `top-month`, `top-all-time`. Default: `"newest"`. |
| `period` | string | For `top-month`: a month such as `2026-10`. For `top-week`: the Monday of the week, such as `2026-11-23`. Leave empty for the current month or week. |
| `keyword` | string | Keep only items whose title (posts, interviews) or name and tagline (products) contains this text. Example: `saas`. Filtering happens on the pages read, so combine it with a high limit. |
| `min_revenue` | integer | Products mode: skip products earning less than this many dollars per month. Example: `10000`. |
| `start_urls` | array | Products mode: product URLs or slugs to start from, for example `https://www.indiehackers.com/product/ghost` or `ghost`. The Actor then follows each product's "More like this" links, as the product list itself is behind a sign-up wall after 18 products. |
| `limit` | integer | Stop after this many items. Example: `100`. Posts: about 200 per feed. Interviews: about 900. Products: about 1 per second. Default: `100`. |
| `includeDetails` | boolean | Posts mode: open every post to add the full text, exact publish and edit dates and the author's display name. Adds $1 per 1,000 posts. Some long articles are cut off by Indie Hackers for visitors who are not signed in. Default: `false`. |

## Examples

**Indie Hackers products with revenue**: Products from the Indie Hackers directory earning at least $10,000 per month, with revenue, founders, business model and website.

```json
{
  "mode": "products",
  "min_revenue": 10000,
  "limit": 100
}
```

**Top Indie Hackers posts of the month**: The top posts of the current month on Indie Hackers with author, upvotes, comments, publish date and full text.

```json
{
  "mode": "posts",
  "feed": "top-month",
  "limit": 100,
  "includeDetails": true
}
```

## Output

One dataset item per result. Main fields: `posted_at`, `type`, `title`, `name`, `author`, `upvotes`, `comments`, `revenue_per_month`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable id: `indiehackers:<post id>`, `indiehackers:product:<slug>` |
| `source` | string | Always `indiehackers` |
| `type` | string | `post`, `product` or `interview` |
| `url` | string | Public page on indiehackers.com |
| `title` | string | Post or interview title |
| `name` | string | Product name (products) or company (interviews) |
| `description` | string | Product tagline |
| `group` | string | Channel in the post URL (`numbers`, `case-studies`, `pricing`, ...) when the post has one; `interviews` for interviews |
| `author` | string | Author's username (posts) or interviewee (interviews) |
| `author_url` | string | Author's profile |
| `author_name` | string | Author's display name (full-post add-on) |
| `upvotes` | integer | Upvotes |
| `comments` | integer | Comments |
| `posted_at` | string | When the post was published, ISO 8601 UTC. Empty on top feeds unless the full-post add-on is on |
| `edited_at` | string | Last edit (full-post add-on) |
| `text` | string | Full post text (full-post add-on) |
| `website` | string | Product website |
| `revenue_display` | string | Revenue as the site shows it (`$800k/mo`, `$20K+ MRR`) |
| `revenue_per_month` | number | Revenue per month in USD: last 30 days for products (exact for the first 18 products, rounded by the site for the rest), lower bound of the MRR range for interviews |
| `revenue_verified` | boolean | Product revenue verified through Stripe |
| `last_full_month_revenue` | number | Revenue of the last full calendar month in USD |
| `last_full_month` | string | Month of last_full_month_revenue, `Oct` |
| `revenue_history` | object | Monthly revenue in USD by month, `{"Apr 2017": 71500}` |
| `traffic_rank` | string | Traffic rank band, `Top 500k` |
| `product_type` | string | Product type, `Software` |
| `categories` | array | What the product does |
| `audience` | array | Who the product is for |
| `platforms` | array | Platforms (Web, iPhone, ...) |
| `business_model` | string | Business model (Subscription, ...) |
| `founders_count` | integer | Number of founders |
| `founders` | array | Founders: name, handle, x_url, bio |
| `started` | string | Start month, `Nov 2012` |
| `social_links` | array | Product's social profiles |
| `scraped_at` | string | When the item was scraped, ISO 8601 UTC |

## Price

Pay per result: $0.40 per 1,000 indie hackers items on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full post text: $1.00 per 1,000. Opens each post: full text, exact publish and edit dates and the author's display name.

Store page, reviews and full documentation: [Indie Hackers Scraper](https://apify.com/carabain-digital/indiehackers-posts?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Indie Hackers Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/indiehackers-posts/)
