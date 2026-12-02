# Is Formula 1 becoming too predictable?

A Power BI report for Liberty Media's commercial team. 76 seasons of race data (1950-2025), five dashboards, one answer and four recommendations.

**Answer: yes, but less than in 2014-2023.** The best team wins more than half of all races, most titles are settled before the final round, and the grid now decides far more of the result than it used to. The 2021 cost cap is the first lever that has measurably spread the wins.

| 58% | 37 of 76 | 55% | 74% → 64% |
|---|---|---|---|
| of races won by the season's top team | title fights that went to the final race | of races won from pole in the 2020s (28% in the 1980s) | top team win share before vs after the 2021 cost cap |

## What the data shows

**Dominance comes in waves.** Every regulation reset handed one team a long run: Mercedes won 74% of races in 2014-20, Red Bull 86% in 2022-23 (95% in 2023 alone).

![Top team win share by season, 2014-2025](images/dominance.png)

**Races are decided on Saturday.** Cars no longer break, pole converts twice as often as in the 1980s and finishers barely move up the order.

![1980s vs 2020s: DNF rate, pole conversion, places gained](images/racecraft.png)

**Some circuits deliver twice the action.** Sepang, Albert Park and Baku produce about twice the places gained per finisher of Zandvoort or Jeddah.

![Top and bottom circuits by places gained, 2010-2025](images/circuits.png)

**The cost cap is working.** Since 2021 the top team's share fell from 74% to 64% and winners per season rose from 4.3 to 5.0.

![No cap vs cost cap](images/cost-cap.png)

## Recommendations

1. **Keep and tighten the cost cap.** It is the one lever with a measurable effect.
2. **Time rule resets, with catch-up tools.** Wind-tunnel allowances, and a review whenever one team wins more than 60% of races.
3. **Build the calendar around action.** Use places gained in hosting decisions and track redesigns.
4. **Put randomness back on Sundays.** Test qualifying and tyre formats that mix the grid.

## How the report works

| Page | Question | Key visuals |
|---|---|---|
| Home | What is the headline answer? | 3 headline numbers, navigation |
| 1. Dominance | How much does the best team win? | KPI cards, KPI picker, decade to season drill-down, dynasties table |
| 2. Title Fights | How often does the title stay open? | Championship bump chart, title margin by dominance level |
| 3. Circuits | Where is the racing most exciting? | World map, action vs predictability scatter, circuit scorecard |
| 4. Race Craft | Why does the fastest car win? | DNF by cause, pole conversion, places gained, pit-stop times |
| 5. Rules | What should Liberty Media do? | 4 recommendations linked to evidence, cost cap comparison |
| Season | What happened in one season? | Drill-through: race-by-race table, points race of the top 3 |

Interaction: cross-filtering, drill-down, drill-through, KPI picker buttons, dynamic titles that rewrite themselves with the selection, one-click filter reset.

## Build

- **Power Query:** 8 Ergast CSVs loaded through a shared `LoadCsv` function. `\N` replaced with nulls, en-US typing, and a buffered list of valid race IDs so no 2026 rows leak into totals. Derived columns for decade, regulation era, cost cap period and an Indy 500 flag (excluded).
- **Star schema:** `results`, `driver_standings` and `pit_stops` as facts; `races`, `drivers`, `constructors`, `circuits`, `status` as dimensions.
- **DAX:** season-level KPIs averaged across any year range with `AVERAGEX` over `VALUES(races[year])`. See [`dax/F1_measures.dax`](dax/F1_measures.dax).
- **Validation:** every KPI recomputed season by season in Python ([`data/kpis_by_year.csv`](data/kpis_by_year.csv)) and checked against the report.

| KPI | Definition | 1950-2025 |
|---|---|---|
| Top team win share | Races won by the season's best team / races, averaged over seasons | 58% |
| Different winners | Distinct race winners per season | 5.2 |
| Title margin % | Champion's points minus runner-up's, as % of champion's | 19% |
| Went to the wire | Seasons still open before the final race | 37 of 76 |
| DNF rate | Non-finishes / starts | 39% |
| Pole conversion | Wins from pole / poles | 43% |
| Places gained | Grid minus finishing position, classified finishers | 3.1 |

Full walkthrough: [`docs/F1_Dashboard_Guide.pdf`](docs/F1_Dashboard_Guide.pdf).

## Team

IE Business School, Master in Business Analytics and Data Science, Data Visualization course, November 2026.
Benjamin Garib, Enrique Ferrer Aznar, Thakur Armaan Singh, Roman Robert Belczyk-Burton, Aseal Alharbi.

Data: [Formula 1 World Championship (1950-2025)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020), Ergast data via Kaggle.

**Stack:** Power BI, Power Query (M), DAX, Python (pandas)
