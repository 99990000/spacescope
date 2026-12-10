# MineralChain

**Global Critical Mineral Supply, Trade & Demand Intelligence**

MineralChain is a static, interactive dashboard exploring country-level historical production, imports, exports, and supply concentration for copper, lithium, nickel, cobalt, and natural graphite.

## Live dashboard

https://99990000.github.io/spacescope/mineralchain/

## Current data edition

- Historical coverage: **1970–2024** (the available years vary by commodity and statistic).
- Primary historical source: British Geological Survey (BGS), *World Mineral Statistics*.
- Browser-readable, static JSON series are mirrored and reshaped by [mineral.watch open data](https://mineral.watch/data/).
- The data catalogue reports 110 commodity series, 190 countries/territories, and 1970–2024 coverage.
- The app fetches only the selected mineral's production and trade series, and caches successful responses in the browser for subsequent use.

## Measures and caveats

| Mineral | Mine production series | Trade series |
|---|---|---|
| Copper | copper-mine | copper |
| Lithium | lithium-minerals | lithium |
| Nickel | nickel-mine | nickel |
| Cobalt | cobalt-mine | cobalt |
| Natural graphite | graphite | graphite |

- Copper, cobalt, and nickel mine production are expressed as metal content in the source catalogue.
- Lithium production uses the BGS "Lithium minerals" series (gross metric tonnes); it is not a lithium-content series.
- Graphite refers to natural graphite.
- Imports and exports are shown as reported country totals. They are not bilateral trade routes.
- The dashboard sums the available reporting-country values for its KPIs. It does not imply that all countries reported in every year or that those sums are a complete world balance.
- Missing country-year values are treated as missing, not as zero.
- Do not compare absolute tonnage between commodities without checking the unit and material basis.
- The top-three share is a descriptive concentration indicator calculated from the reporting-country values. It is not a formal competition-law or geopolitical risk score.
- This first version focuses on historical production and trade. Scenario-based demand forecasts and reserve analysis are planned for a later data phase and will be added only after their downloadable source files are validated.

## Data licence and attribution

The compiled JSON collection at mineral.watch is stated as **CC BY-NC-SA 4.0**. Use this student dashboard for non-commercial educational purposes, cite the compiler and original publisher, and keep adaptations under the applicable share-alike terms. Underlying statistics remain with their publishers.

- Compiler and open-data catalogue: [mineral.watch data catalogue](https://mineral.watch/data/)
- Original production/trade source: [British Geological Survey — World Mineral Statistics](https://www.bgs.ac.uk/mineralsuk/statistics/world-mineral-statistics/)
- Latest supplementary official publication for a future update: [USGS Mineral Commodity Summaries 2026](https://pubs.usgs.gov/publication/mcs2026)
- Demand-scenario source for a later phase: [IEA Critical Minerals Dataset](https://www.iea.org/data-and-statistics/data-product/critical-minerals-dataset)

## How it works

No build tools or backend are required. Open `index.html` through GitHub Pages or a local HTTP server. The dashboard uses vanilla JavaScript and native SVG charts. It requests static JSON from mineral.watch and stores successful responses in browser local storage as a fallback for later visits.

## Project structure

```
mineralchain/
  index.html
  README.md
```

## Project status

Version 0.1 — initial working dashboard foundation. The visualisation and filtering layer is implemented; the source data is loaded on first visit from the credited public JSON catalogue. Before adding further indicators, validate their units, scope, and publication year against the original source documentation.
