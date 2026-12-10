# Population Atlas

**People · Places · Change**

Population Atlas is a responsive interactive dashboard for exploring population growth over time and comparing countries and World Bank regions. It uses an editorial light theme and a distinct layout from SpaceScope.

## Live site

https://99990000.github.io/spacescope/population-atlas/

## Dashboard features

- World population trend from 1960–2025.
- Regional population trajectories for the seven World Bank regions.
- Regional population-share pie chart.
- Top-country population ranking.
- Country population added over the selected period.
- Search suggestions and an exact country-selection view.
- Country-specific start population, end population, people added/lost, total percentage change and compound annual growth rate (CAGR).
- Country-specific annual population trend chart for the selected year range.
- World population growth by decade.
- Top 10 country population concentration versus the rest of the world.
- Regional comparison table: starting population, ending population, people added, percent change and world share.
- Start-year, end-year, region and country-search filters.
- Country ranking table with population, world share and annual change.

## Data and methodology

The page reads its historical data from `population-data.json`, bundled in this folder and served from the same GitHub Pages site. The historical charts and filters do not require a browser-time API request.

The bundled file contains annual population observations for **215 countries and economies from 1960 through 2025**, the World total and the seven World Bank regional aggregates. Country observations come from World Bank World Development Indicators, indicator **SP.POP.TOTL — Population, total**, packaged in the [DataHub population dataset](https://github.com/datasets/population). Country-to-region assignments are from [World Bank country classification metadata](https://github.com/MafiAtUN/country-classification-commons).

The World Bank reports population as a midyear estimate and counts all residents regardless of legal status or citizenship. The latest year in the bundled series is 2025. The regional pie and regional trajectories use the published World Bank regional aggregate series. Country charts and tables exclude aggregate rows to avoid double counting. Country population added is the end-year value minus the start-year value. For an exact country selection, the focus panel also calculates percentage change = (end population ÷ start population − 1) × 100, and compound annual growth rate (CAGR) = (end population ÷ start population)^(1 ÷ elapsed years) − 1. The selected country's annual trend chart uses the same start and end years. Decade growth uses the first and last available years in each decade within the chosen year range. Top 10 concentration compares the ten largest country observations with the World total.

Population counts alone do not measure age structure, migration causes, fertility, mortality, population density or urbanisation; those topics need separate datasets.

**Attribution:** World Bank, World Development Indicators, SP.POP.TOTL (CC BY 4.0); population series packaged by DataHub. Country-region metadata: World Bank classifications as republished by the Country and Region Metadata project.

Official indicator: https://data.worldbank.org/indicator/SP.POP.TOTL

## Run locally

Open `index.html` in a modern browser. An internet connection is needed for Chart.js and Google Fonts. Population data itself loads from the local JSON file.

## Hosting

This project is published from the `population-atlas/` folder in the `99990000/spacescope` GitHub Pages repository.
