# Population Atlas

**People · Places · Change**

Population Atlas is a responsive interactive dashboard for exploring population growth over time and comparing countries and World Bank regions. It has its own editorial light theme and a distinct layout from SpaceScope.

## Live site

https://99990000.github.io/spacescope/population-atlas/

## Features

- World population trend, 1960–2025.
- Start-year and end-year filters.
- Regional population-share pie chart using World Bank regional aggregate series.
- Top-country population bar chart.
- Country search and World Bank region filter.
- Country population rankings, world-population share and annual growth.

## Data and methodology

The page reads its historical data from `population-data.json`, bundled in this folder and served from the same GitHub Pages site. No browser-time World Bank API request is needed for the historical charts or filters.

The bundled file contains annual population observations for **215 countries and economies from 1960 through 2025**, the World total, and the seven World Bank regional aggregates. The country observations come from World Bank World Development Indicators, indicator **SP.POP.TOTL — Population, total**, packaged in the [DataHub population dataset](https://github.com/datasets/population). Country-to-region assignments are taken from the [country classification metadata repository](https://github.com/MafiAtUN/country-classification-commons).

The World Bank reports population as a midyear estimate and counts all residents regardless of legal status or citizenship. The most recent year in the bundled series is 2025; later estimates are not represented in this snapshot. The regional pie chart uses the official World Bank regional aggregate observations rather than summing country values. Country charts and tables exclude aggregate rows to avoid double counting. Countries with missing values for a selected year are omitted from that year's ranking.

**Attribution:** World Bank, World Development Indicators, SP.POP.TOTL (CC BY 4.0); population series packaged by DataHub. Country-region metadata: World Bank classifications as republished by the Country and Region Metadata project.

Official indicator: https://data.worldbank.org/indicator/SP.POP.TOTL

## Run locally

Open `index.html` in a modern browser. An internet connection is needed for Chart.js and Google Fonts. The population data itself loads from the local JSON file.

## Hosting

This project is published from the `population-atlas/` folder in the `99990000/spacescope` GitHub Pages repository.
