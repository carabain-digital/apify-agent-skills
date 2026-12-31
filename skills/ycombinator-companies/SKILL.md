---
name: ycombinator-companies
description: "Scrape the Y Combinator company directory: filter by batch, industry, region, team size, status and hiring. Name, one-liner, description, batch, website, location, team size and jobs, with founders (names, titles, LinkedIn) as an add-on. Runs the Apify Actor carabain-digital/ycombinator-companies. Use for tasks like: YC fintech startups in Europe; YC startups that are hiring, with founders."
---

# Y Combinator Companies Scraper

Scrape the Y Combinator company directory: filter by batch, industry, region, team size, status and hiring. Name, one-liner, description, batch, website, location, team size and jobs, with founders (names, titles, LinkedIn) as an add-on.

Runs on Apify as the Actor [`carabain-digital/ycombinator-companies`](https://apify.com/carabain-digital/ycombinator-companies?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 5,555 companys with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~ycombinator-companies/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~ycombinator-companies/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"industry": "Fintech", "region": "Europe", "status": "Active", "limit": 500}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/ycombinator-companies").call(run_input={'industry': 'Fintech', 'region': 'Europe', 'status': 'Active', 'limit': 500})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/ycombinator-companies`.

## Input

| Field | Type | Description |
|---|---|---|
| `keyword` | string | Free-text search over name, one-liner, description and tags, like the search box on the site. Example: `AI agents`. Leave empty for every company. |
| `batch` | string | One or more batches, comma separated: `Winter 2022` or the short code `W22` (W = Winter, S = Summer, X = Spring, F = Fall). Example: `W24, S24, X25`. Leave empty for all batches. |
| `industry` | string | One or more industries, comma separated, as on the site: `B2B`, `Consumer`, `Fintech`, `Healthcare`, `Industrials`, `Real Estate and Construction`, `Education`, `Government`, `Security`, ... A sub-industry such as `Payments` or `Analytics` works too. Example: `Fintech, Healthcare`. |
| `region` | string | One or more regions or countries, comma separated: `Europe`, `United Kingdom`, `India`, `Germany`, `Latin America`, `Remote`, ... Example: `Europe, United Kingdom`. An unknown value returns the list of valid ones. |
| `status` | string | One or more of `Active`, `Inactive`, `Acquired`, `Public`, comma separated. Example: `Active`. Leave empty for every status. |
| `min_team_size` | integer | Only companies with at least this many people. Example: `10`. |
| `max_team_size` | integer | Only companies with at most this many people. Example: `50`. |
| `is_hiring` | boolean | Keep only companies with open jobs on Work at a Startup. Default: `false`. |
| `top_company` | boolean | Keep only the companies YC marks as top companies. Default: `false`. |
| `limit` | integer | Stop after this many companies, newest batch first. Example: `500`. The directory has about 6,400; set `10000` for all of them. Default: `100`. |
| `includeDetails` | boolean | Opens each company page and adds the founders (name, title, bio, LinkedIn, Twitter), open jobs and their count, year founded, social links and YC partner. Charged as a separate add-on event per company. Default: `false`. |

## Examples

**YC fintech startups in Europe**: Active Y Combinator fintech companies in Europe with name, one-liner, website, location, team size and whether they are hiring. Export to JSON, CSV or Excel.

```json
{
  "industry": "Fintech",
  "region": "Europe",
  "status": "Active",
  "limit": 500
}
```

**YC startups that are hiring, with founders**: Y Combinator companies from the last batches that have open jobs, with founder names, titles and LinkedIn links plus the open jobs. Export to JSON, CSV or Excel.

```json
{
  "batch": "S25, F25, X26, S26",
  "is_hiring": true,
  "includeDetails": true,
  "limit": 200
}
```

## Output

One dataset item per result. Main fields: `name`, `batch_short`, `one_liner`, `website`, `location`, `team_size`, `status`, `is_hiring`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID, `yc:<company id>` |
| `source` | string | Always `ycombinator` |
| `url` | string | Company page on ycombinator.com |
| `slug` | string | Company slug on ycombinator.com |
| `name` | string | Company name |
| `one_liner` | string | One-line pitch |
| `description` | string | Long description of the company, as the founders wrote it |
| `batch` | string | YC batch, full name |
| `batch_short` | string | YC batch code: W/S/X/F plus the year (X = Spring) |
| `website` | string | Company website |
| `location` | string | Office locations as listed, separated by `;` |
| `regions` | array | Countries and areas YC files the company under (also the values of the Region filter) |
| `industry` | string | Main industry |
| `subindustry` | string | Sub-industry, `Industry -> Sub` |
| `industries` | array | Industry and sub-industry labels (the values of the Industry filter) |
| `tags` | array | Free tags the company carries |
| `team_size` | integer | Team size as the company reports it |
| `status` | string | Active, Inactive, Acquired or Public |
| `stage` | string | Company stage (Early, Growth, ...) |
| `is_hiring` | boolean | True when the company has open jobs on Work at a Startup |
| `top_company` | boolean | True for the companies YC marks as top companies |
| `nonprofit` | boolean | True for nonprofits |
| `former_names` | array | Earlier names of the company |
| `logo_url` | string | Small logo image |
| `year_founded` | integer | Year the company was founded. Only with the Full details add-on; empty or null otherwise. |
| `founders` | array | Public founder profiles from the company page: `name`, `title`, `bio`, `linkedin_url`, `twitter_url`. Only with the Full details add-on; empty or null otherwise. |
| `jobs_count` | integer | Number of open jobs on the company page. Only with the Full details add-on; empty or null otherwise. |
| `jobs` | array | Open jobs: `title`, `role`, `type`, `location`, `url`. Only with the Full details add-on; empty or null otherwise. |
| `linkedin_url` | string | Company LinkedIn page. Only with the Full details add-on; empty or null otherwise. |
| `twitter_url` | string | Company Twitter / X page. Only with the Full details add-on; empty or null otherwise. |
| `github_url` | string | Company GitHub page. Only with the Full details add-on; empty or null otherwise. |
| `crunchbase_url` | string | Company Crunchbase page. Only with the Full details add-on; empty or null otherwise. |
| `partner` | string | YC group partner of the company. Only with the Full details add-on; empty or null otherwise. |
| `scraped_at` | string | When the run collected the company, UTC ISO 8601 |

## Price

Pay per result: $0.90 per 1,000 companys on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.
- Full details: $1.00 per 1,000. Opens each company page: founders with titles, bios, LinkedIn and Twitter, open jobs and their count, year founded, social links and YC partner.

Store page, reviews and full documentation: [Y Combinator Companies Scraper](https://apify.com/carabain-digital/ycombinator-companies?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Y Combinator Companies Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/ycombinator-companies/)
