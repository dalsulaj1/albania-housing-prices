# Albania housing prices and rents, monthly (hyrja.al price index)

Monthly median asking prices per m², median asking rents and gross rental yields for apartments in Albanian cities
(Tirana, Durrës, Vlora, Saranda, Fier and others as data allows), by city and layout (1+1, 2+1, 3+1).

- **Source:** hyrja.al, a property marketplace for Albania. Figures are calculated from live listings on hyrja.al.
- **Live report and method:** https://hyrja.al/en/market-report (Albanian: https://hyrja.al/raporti-i-tregut)
- **Always-current file:** https://hyrja.al/en/market-report.csv (one month per file:
  `https://hyrja.al/en/market-report/YYYY-MM.csv`)
- **Licence:** CC BY 4.0. Credit "hyrja.al price index" with a link to https://hyrja.al/en/market-report.
- **Coverage:** from October 2026, updated monthly.

## Important
These are **asking prices** (what sellers and landlords advertise), not the prices at which homes actually sold or were
rented. A median is published only when at least 5 listings are behind it; an empty cell means fewer than 5.

## Columns
| column | meaning |
|---|---|
| month | YYYY-MM |
| city, city_id | city name and a stable id |
| segment | `all` or a layout: 1+1 (one bedroom), 2+1, 3+1 |
| median_price_per_m2_eur | median asking price per m², EUR |
| n_for_sale | apartments for sale behind the figures |
| median_price_eur | median asking price, EUR |
| median_rent_eur_month | median asking monthly rent, EUR |
| n_for_rent | apartments for rent behind the figures |
| median_rent_per_m2_eur | median monthly rent per m², EUR |
| gross_yield_pct | estimated gross rental yield (annual rent / price), % |
| change_vs_prev_month_pct | change in median price per m² against the previous month, % |

## Suggested uses
Rent vs income studies, city comparisons, yield maps, student projects on the Albanian housing market.
Official series for context: Bank of Albania house price index, INSTAT.

## Citation
hyrja.al price index, <month>. https://hyrja.al/en/market-report (CC BY 4.0)
