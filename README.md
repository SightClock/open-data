# SightClock open data: when attractions are least busy, and what official tickets cost

Monthly online interest, when-to-go scores and observed official ticket prices for major attractions in 22 cities — the data behind [sightclock.com](https://sightclock.com/en/). Snapshot of 2026-12-15; the live files are regenerated daily at <https://sightclock.com/en/data/>.

## Least busy months and official prices by city

Each city file lists every attraction with its least busy and busiest month, the best month by our when-to-go score, and the official adult ticket price with the date it was checked.

| City | Country | Attractions | With official price | Most common least busy months | Charts and live pages |
|---|---|---|---|---|---|
| [Amsterdam](cities/amsterdam.md) | Netherlands | 22 | 9 | December, January | [report](https://sightclock.com/en/research/amsterdam/) · [site](https://sightclock.com/en/netherlands/amsterdam/) |
| [Athens](cities/athens.md) | Greece | 38 | 11 | December, February | [report](https://sightclock.com/en/research/athens/) · [site](https://sightclock.com/en/greece/athens/) |
| [Barcelona](cities/barcelona.md) | Spain | 28 | 12 | December, January | [report](https://sightclock.com/en/research/barcelona/) · [site](https://sightclock.com/en/spain/barcelona/) |
| [Berlin](cities/berlin.md) | Germany | 46 | 24 | December, November | [report](https://sightclock.com/en/research/berlin/) · [site](https://sightclock.com/en/germany/berlin/) |
| [Budapest](cities/budapest.md) | Hungary | 28 | 11 | February, December | [report](https://sightclock.com/en/research/budapest/) · [site](https://sightclock.com/en/hungary/budapest/) |
| [Dubai](cities/dubai.md) | United Arab Emirates | 15 | 2 | July, June | [report](https://sightclock.com/en/research/dubai/) · [site](https://sightclock.com/en/united-arab-emirates/dubai/) |
| [Florence](cities/florence.md) | Italy | 29 | 16 | December, July | [report](https://sightclock.com/en/research/florence/) · [site](https://sightclock.com/en/italy/florence/) |
| [Granada](cities/granada.md) | Spain | 14 | 10 | August, December | [report](https://sightclock.com/en/research/granada/) · [site](https://sightclock.com/en/spain/granada/) |
| [Istanbul](cities/istanbul.md) | Turkey | 42 | 12 | December, February | [report](https://sightclock.com/en/research/istanbul/) · [site](https://sightclock.com/en/turkey/istanbul/) |
| [Lisbon](cities/lisbon.md) | Portugal | 27 | 19 | December, February | [report](https://sightclock.com/en/research/lisbon/) · [site](https://sightclock.com/en/portugal/lisbon/) |
| [London](cities/london.md) | United Kingdom | 40 | 21 | December, June | [report](https://sightclock.com/en/research/london/) · [site](https://sightclock.com/en/united-kingdom/london/) |
| [Madrid](cities/madrid.md) | Spain | 31 | 9 | December, August | [report](https://sightclock.com/en/research/madrid/) · [site](https://sightclock.com/en/spain/madrid/) |
| [Milan](cities/milan.md) | Italy | 20 | 9 | December, June | [report](https://sightclock.com/en/research/milan/) · [site](https://sightclock.com/en/italy/milan/) |
| [New York](cities/new-york.md) | United States | 46 | 10 | June, February | [report](https://sightclock.com/en/research/new-york/) · [site](https://sightclock.com/en/united-states/new-york/) |
| [Paris](cities/paris.md) | France | 39 | 12 | December, February | [report](https://sightclock.com/en/research/paris/) · [site](https://sightclock.com/en/france/paris/) |
| [Prague](cities/prague.md) | Czechia | 17 | 12 | February, July | [report](https://sightclock.com/en/research/prague/) · [site](https://sightclock.com/en/czechia/prague/) |
| [Rome](cities/rome.md) | Italy | 40 | 10 | December, August | [report](https://sightclock.com/en/research/rome/) · [site](https://sightclock.com/en/italy/rome/) |
| [Seville](cities/seville.md) | Spain | 15 | 9 | December, July | [report](https://sightclock.com/en/research/seville/) · [site](https://sightclock.com/en/spain/seville/) |
| [Singapore](cities/singapore.md) | Singapore | 34 | 13 | December, June | [report](https://sightclock.com/en/research/singapore/) · [site](https://sightclock.com/en/singapore/singapore/) |
| [Tokyo](cities/tokyo.md) | Japan | 42 | 10 | June, December | [report](https://sightclock.com/en/research/tokyo/) · [site](https://sightclock.com/en/japan/tokyo/) |
| [Venice](cities/venice.md) | Italy | 17 | 10 | December, November | [report](https://sightclock.com/en/research/venice/) · [site](https://sightclock.com/en/italy/venice/) |
| [Vienna](cities/vienna.md) | Austria | 40 | 22 | February, June | [report](https://sightclock.com/en/research/vienna/) · [site](https://sightclock.com/en/austria/vienna/) |

## Files

| File | Rows | What it is |
|---|---|---|
| `attention-index.csv` | 670 | Online interest by month for each attraction: index 100 = the attraction's average month, from English Wikipedia page views (user traffic) over the last three years; plus the quietest and busiest month and the spread. |
| `when-to-go.csv` | 670 | Our when-to-go score (0–100) by month: low interest, weather fit for indoor/outdoor places, public holidays. Method: <https://sightclock.com/en/methodology/when-to-go-score/>. |
| `official-prices.csv` | 273 | Standard adult ticket price as shown on the attraction's official website, with the ticket label, the date we viewed it and the source URL. |
| `attractions.json` | — | The attractions with Wikidata id, coordinates, type, city and country. |
| `index.json` | — | Schema version, licence, source notes and generation time. |
| `cities/*.md` | — | One readable table per city, built from the files above. |
| `CITATION.cff` | — | Citation metadata (GitHub shows "Cite this repository"). |

Attractions are identified by their Wikidata id (`qid`), so the files join with each other and with Wikidata.

## Method in short

Full method, formulas and versions: [METHODOLOGY.md](METHODOLOGY.md); changes: [CHANGELOG.md](CHANGELOG.md).

- **Online interest** is not footfall. It is how often people open the attraction's English Wikipedia article, a public proxy for attention that is available for every attraction in the same way. Details: <https://sightclock.com/en/methodology/attention-index/>.
- **Official prices** are observed by a person or an agent viewing the public page of the official website; every row has its date and URL. Prices change — check the source before relying on a number. Details: <https://sightclock.com/en/methodology/how-we-check-prices/>.

## Studies built on this data

One report per city with charts (least busy months, crowd calendar by attraction, official ticket prices, the city among other cities) and cross-city studies: <https://sightclock.com/en/research/>. Each report offers its own CSV and chart images under the same licence.

## Where else it is published

- Zenodo (citable, DOI [10.5281/zenodo.25166229](https://doi.org/10.5281/zenodo.25166229))
- Kaggle: <https://www.kaggle.com/datasets/sightclock/attractions-least-busy-months-and-ticket-prices>
- Hugging Face: <https://huggingface.co/datasets/sightclock/attractions-least-busy-months-and-ticket-prices>
- Live files, regenerated daily: <https://sightclock.com/en/data/>

## Licence and how to cite

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it for anything, including commercial work; give credit:

> SightClock, "SightClock open data: least busy months and official ticket prices of tourist attractions", Zenodo, https://doi.org/10.5281/zenodo.25166229 (snapshot 2026-12-15).

Underlying sources: Wikimedia page views (CC0), Wikidata (CC0), NOAA GHCN-Daily and NOAA Global Summary of the Day (public domain), official websites (facts only).
