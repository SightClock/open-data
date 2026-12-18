# Methodology

How the numbers on [sightclock.com](https://sightclock.com/en/) and in this dataset are made. Each section names its version; a change of formula, rule or source gets a new version and a line in [CHANGELOG.md](CHANGELOG.md). The full method pages on the site: <https://sightclock.com/en/methodology/>.

Partner data (Tiqets, WeGoTrip) is shown on the site but is **not** part of this open dataset; the files here contain only our own measurements and open sources.

## 1. Online interest index and the least busy month (in the files)

`attention-index.csv` — how much attention an attraction gets on English Wikipedia, month by month, relative to its own average month (= 100). A proxy for attention, **not** visitor numbers.

- AI(μ) = mean over the full calendar years in the window of (page views in month μ ÷ mean monthly page views of that year) × 100, rounded. Window: the last 36 full months; with fewer than two full years, rolling 12-month windows; with fewer than 24 months, no index.
- Input: monthly page views of the English Wikipedia article (all platforms, user traffic only), Wikimedia Analytics API (CC0). Renamed articles are joined month by month.
- News spikes: a month above 3 × the median month of its year is capped at 3 × median and flagged.
- Least busy month = lowest index, busiest = highest (ties: all tied months are named on the site; the files keep the earliest). Spread = highest − lowest; under 35 points the year counts as flat.
- Method page: <https://sightclock.com/en/methodology/attention-index/>

## 2. When-to-go score (in the files)

`when-to-go.csv` — an editorial score 0–100 per month. Version **wtg-1**. Not a measurement of crowding.

- quiet(μ) = clamp((130 − AI(μ)) / 60, 0, 1)
- weather(μ) = 1 comfortable or weather-independent · 0.5 often wet · 0.5 cold · 0.4 hot (long-term climate normals)
- holiday(μ) = 1 − min(1, nationwide public holiday days in the month / 4) (destination country only)
- score(μ) = round(100 × (0.5·quiet + 0.35·weather + 0.15·holiday)); a missing part is dropped and the other weights rescaled; no interest index → no score.
- Words: Very good 80–100 · Good 65–79 · OK 50–64 · Fair 35–49 · Poor 0–34.
- Method page: <https://sightclock.com/en/methodology/when-to-go-score/>

## 3. Official ticket prices (in the files)

`official-prices.csv` — the standard adult ticket price as the attraction's official website shows it, recorded by viewing the public page once, like a visitor: amount, currency, ticket label, date, URL. No scripts against ticket sites, no logins, no purchases, no copied texts or images.

- Freshness on the site: up to 14 days shown as current; 15–45 days shown with its age; over 45 days the number is hidden; rechecked about every 30 days.
- Records are append-only; a correction is a new record.
- Method page: <https://sightclock.com/en/methodology/how-we-check-prices/>

## 4. Partner prices "from €X" and "≈ €/$" (site only)

- **Tiqets**: the product's current listed price from the partner catalogue, shown with the date we read it.
- **WeGoTrip** "from €X": the adult price of the product — the cheapest per-adult ticket plus the cheapest per-adult audio level when sold separately; a product without an adult ticket is not compared.
- Partner offers are ordered: official option first, then standard entry by price; tours, audio guides and combos are listed apart. Commission never decides the order. <https://sightclock.com/en/methodology/how-we-order-options/>
- **≈ €/$**: the seller's own currency stays the fact; next to it an approximation at the European Central Bank euro reference rate of the day (UAE dirham: the official US-dollar peg 3.6725). Rates are not stored; no rate → no approximation.

## 5. Cheapest-days calendar (site only, since 2026-12-18)

"When are <place> tickets cheapest?" — the current listed price of every visit date in the next 60 days, from our own checks of the partner's availability calendar (dates in the next 30 days up to 3 times a day, later dates once a day). **Current prices by date, not a price history.**

- Product: the closest thing to an entry ticket that is tracked — admission → entry + tour → guided tour → other; the cheapest of that kind.
- Shown with at least 7 dates that have a price. A date without tickets on sale is "no tickets" (closed or sold out — not guessed); a date not checked in the last 26 h is "?".
- "Varies" = highest ≥ 1.05 × lowest. Colours split the range in thirds. A weekday is called the cheapest (or dearest) only when it alone holds that place by median price.
- A flat price is reported as "the date does not change the price".

## 6. Price history and "Price dropped N%" (site only, since 2026-12-18)

For each partner row of the ticket table: one price per day — the same price the table shows (Tiqets catalogue price, WeGoTrip adult price) — in the row's currency only. Rules version **ph-1**.

- Window: the last 30 days. Shown with ≥ 14 days of coverage and ≥ 10 observed days, while the last observation is at most 2 days old (owner's decision: start at 14 days, grow to 30).
- Days not observed are gaps, never filled in. Several checks on one day count once (the day's median).
- Usual price = median of the window; range = lowest–highest.
- **Price dropped N%**: the latest change of the daily price is a fall of at least 5 % **and** the price is now below the window's median. A price coming back down after a short rise is not a drop.
- **Lowest price we have seen**: the current price is the window's minimum and below its median.
- Past prices do not promise future ones; no forecasts.

## 7. City pass calculator (site only)

Difference = sum of separate official tickets for the places you plan to visit − pass price. Break-even = the smallest number of included places (most expensive first) at which the difference reaches zero. Passes with "choose N", daily caps or "first N free" rules are computed under those rules; an unknown reference price is stated, not guessed; plans needing more than 80 % of the pass validity are flagged. <https://sightclock.com/en/methodology/pass-break-even/>

## Licence

Data and this text: CC BY 4.0 — free to use with a link to <https://sightclock.com/en/> or this repository.
