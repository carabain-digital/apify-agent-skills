---
name: spotify-play-counts
description: "Spotify play counts per track and artist monthly listeners, followers and world rank without login. Paste artist, album, track or playlist URLs or search songs; get one row per track with streams, album, date, duration. JSON, CSV, Excel. Runs the Apify Actor carabain-digital/spotify-play-counts. Use for tasks like: Play counts of every track on an album; Artist monthly listeners and top track play counts; Play counts of a playlist, e.g. Top 50 Global; Whole catalog of an artist with play counts."
---

# Spotify Play Count & Listeners Scraper

Spotify play counts per track and artist monthly listeners, followers and world rank without login. Paste artist, album, track or playlist URLs or search songs; get one row per track with streams, album, date, duration. JSON, CSV, Excel.

Runs on Apify as the Actor [`carabain-digital/spotify-play-counts`](https://apify.com/carabain-digital/spotify-play-counts?fpr=4ijnom), billed per result to the user's own Apify account.

Some links to Apify are referral links: we may earn a commission if you sign up through them.

## Setup

The user needs an Apify API token in `APIFY_TOKEN` ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). No Apify account yet? [Sign up free](https://console.apify.com/sign-up?fpr=4ijnom): no credit card needed, and the Free plan includes $5 of credit every month, enough for about 3,703 track or artists with this Actor.

## Run it

Apify API, waits for the run and returns the items (up to 5 minutes; for bigger runs start it with `POST /v2/acts/carabain-digital~spotify-play-counts/runs` and read the dataset afterwards):

```bash
curl -X POST 'https://api.apify.com/v2/acts/carabain-digital~spotify-play-counts/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"startUrls": ["https://open.spotify.com/album/6dVIqQ8qmQ5GBnJ9shOYGE"], "maxItems": 100}'
```

Python 3.11 or newer (`pip install "apify-client>=3"`):

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("carabain-digital/spotify-play-counts").call(run_input={'startUrls': ['https://open.spotify.com/album/6dVIqQ8qmQ5GBnJ9shOYGE'], 'maxItems': 100})
items = client.dataset(run.default_dataset_id).list_items().items
```

MCP: add the Apify MCP server with this Actor as a tool: `https://mcp.apify.com/?tools=carabain-digital/spotify-play-counts`.

## Input

| Field | Type | Description |
|---|---|---|
| `startUrls` | array | Artists, albums, tracks and playlists, one per line, as copied from open.spotify.com or Spotify's Share menu: `https://open.spotify.com/album/6dVIqQ8qmQ5GBnJ9shOYGE`, `https://open.spotify.com/artist/4Z8W4fKeB5YxbusRsdQVPb`, `https://open.spotify.com/intl-de/track/7c378mlmubSu7NGkLFa4sN` or `spotify:playlist:37i9dQZEVXbMDoHDwVN2tF`. An album or playlist returns one row per track; an artist returns an artist row (monthly listeners) plus its top tracks, or its whole catalog with the option below; a track returns itself. |
| `searchQueries` | array | Optional song searches, one per line, answered with the matching tracks and their play counts. Examples: `radiohead creep`, `lofi beats`. Each query returns up to Max items tracks. |
| `maxItems` | integer | Stops each URL and each search after this many tracks (an artist's own row comes on top). Example: `200`. Spotify lists 10 top tracks per artist: turn on the whole catalog for more. Default: `50`. |
| `includeDiscography` | boolean | For artist URLs, also read every album, single and EP of the artist (up to Max tracks per input) instead of only the 10 top tracks. Slower: about 0.3 s per album. Default: `false`. |

## Examples

**Play counts of every track on an album**: Stream counts for every track of an album, with track number, duration, explicit flag and release date. Replace the album URL with your own.

```json
{
  "startUrls": [
    "https://open.spotify.com/album/6dVIqQ8qmQ5GBnJ9shOYGE"
  ],
  "maxItems": 100
}
```

**Artist monthly listeners and top track play counts**: Monthly listeners, followers, world rank and top cities of artists plus the play counts of their 10 top tracks. Add as many artist URLs as you like.

```json
{
  "startUrls": [
    "https://open.spotify.com/artist/4Z8W4fKeB5YxbusRsdQVPb",
    "https://open.spotify.com/artist/06HL4z0CvFAxyc27GXpf02"
  ],
  "maxItems": 10
}
```

**Play counts of a playlist, e.g. Top 50 Global**: Every track of a Spotify playlist with its play count, artists, album and release date. Prefilled with Top 50 - Global; paste any public playlist.

```json
{
  "startUrls": [
    "https://open.spotify.com/playlist/37i9dQZEVXbMDoHDwVN2tF"
  ],
  "maxItems": 200
}
```

**Whole catalog of an artist with play counts**: Every album, single and EP track of an artist with play counts, sorted as Spotify lists releases. Up to 500 tracks per artist.

```json
{
  "startUrls": [
    "https://open.spotify.com/artist/4Z8W4fKeB5YxbusRsdQVPb"
  ],
  "includeDiscography": true,
  "maxItems": 500
}
```

## Output

One dataset item per result. Main fields: `type`, `name`, `artistName`, `albumName`, `playcount`, `monthlyListeners`, `releaseDate`, `url`.

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable ID: `spotify:track:<id>` or `spotify:artist:<id>` |
| `source` | string | Always `spotify` |
| `type` | string | `track` or `artist` |
| `url` | string | Link to the track or artist on open.spotify.com |
| `name` | string | Track title or artist name |
| `artistName` | string | Main artist |
| `artists` | array | All artists of the track (main first), names |
| `artistIds` | array | Spotify ids of those artists |
| `albumName` | string | Album, single or EP the track is on (tracks only) |
| `albumId` | string | Spotify id of that album |
| `albumUrl` | string | Link to that album |
| `releaseDate` | string | Release date of the album, `YYYY-MM-DD` (the 1st for year-only releases) |
| `playcount` | integer | Total plays (streams) of the track, as the Spotify app shows it |
| `durationMs` | integer | Track length in milliseconds |
| `explicit` | boolean | Marked explicit |
| `trackNumber` | integer | Position on its disc |
| `discNumber` | integer | Disc number |
| `playable` | boolean | Playable in the Spotify web player (false: removed or region-locked for the Actor's exit) |
| `imageUrl` | string | Album cover (tracks) or artist photo (artists), 640 px |
| `monthlyListeners` | integer | Artist rows: monthly listeners |
| `followers` | integer | Artist rows: followers |
| `worldRank` | integer | Artist rows: Spotify's world rank by monthly listeners (null when unranked) |
| `topCities` | array | Artist rows: top 5 cities by listeners, each `{city, country, listeners}` |
| `verified` | boolean | Artist rows: verified artist |
| `biography` | string | Artist rows: biography as plain text |
| `externalLinks` | object | Artist rows: social links by network |
| `inputUrl` | string | The start URL or search query this row came from |
| `position` | integer | Position within that input |
| `scraped_at` | string | UTC time of the request |

## Price

Pay per result: $1.35 per 1,000 track or artists on the Apify Free plan, less on paid plans. No subscription; Apify bills the run to the user's account.

Store page, reviews and full documentation: [Spotify Play Count & Listeners Scraper](https://apify.com/carabain-digital/spotify-play-counts?fpr=4ijnom)

Guide with use cases, a tutorial and FAQ: [Spotify Play Count & Listeners Scraper on data.carabaindigital.com](https://data.carabaindigital.com/actors/spotify-play-counts/)
