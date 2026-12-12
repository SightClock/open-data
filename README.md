# SightClock open data: when attractions are least busy, and what official tickets cost

Monthly online interest, when-to-go scores and observed official ticket prices for major attractions in 18 cities — the data behind [sightclock.com](https://sightclock.com/en/). Snapshot of 2026-12-12; the live files are regenerated daily at <https://sightclock.com/en/data/>.

## Files

| File | Rows | What it is |
|---|---|---|
| `attention-index.csv` | 466 | Online interest by month for each attraction: index 100 = the attraction's average month, from English Wikipedia page views (user traffic) over the last three years; plus the quietest and busiest month and the spread. |
| `when-to-go.csv` | 466 | Our when-to-go score (0–100) by month: low interest, weather fit for indoor/outdoor places, public holidays. Method: <https://sightclock.com/en/methodology/when-to-go-score/>. |
| `official-prices.csv` | 188 | Standard adult ticket price as shown on the attraction's official website, with the ticket label, the date we viewed it and the source URL. |
| `attractions.json` | — | The attractions with Wikidata id, coordinates, type, city and country. |
| `index.json` | — | Schema version, licence, source notes and generation time. |

Attractions are identified by their Wikidata id (`qid`), so the files join with each other and with Wikidata.

## Method in short

- **Online interest** is not footfall. It is how often people open the attraction's English Wikipedia article, a public proxy for attention that is available for every attraction in the same way. Details: <https://sightclock.com/en/methodology/attention-index/>.
- **Official prices** are observed by a person or an agent viewing the public page of the official website; every row has its date and URL. Prices change — check the source before relying on a number. Details: <https://sightclock.com/en/methodology/how-we-check-prices/>.

## Studies built on this data

One report per city with charts (least busy months, crowd calendar by attraction, official ticket prices, the city among other cities) and cross-city studies: <https://sightclock.com/en/research/>. Each report offers its own CSV and chart images under the same licence.

## Licence and how to cite

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it for anything, including commercial work; give credit:

> SightClock, "Open data: online interest, when-to-go scores and official prices", https://sightclock.com/en/data/ (snapshot 2026-12-12).

Underlying sources: Wikimedia page views (CC0), Wikidata (CC0), NOAA GHCN-Daily (public domain), official websites (facts only).
