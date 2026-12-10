# Population Atlas

**People · Places · Change**

Population Atlas is a responsive interactive dashboard for exploring population growth over time and comparing countries and World Bank regions. It is deliberately designed as a separate project from SpaceScope, with an editorial light theme and a different layout.

## Live site

https://99990000.github.io/spacescope/population-atlas/

## Features

- World population trend over the available annual time series.
- Start-year and end-year filters.
- Regional population-share pie chart.
- Top-country population bar chart.
- Country search and region filtering.
- Population change and country-ranking table.

## Data source

The dashboard requests the World Bank World Development Indicators population series, **SP.POP.TOTL — Population, total**, from the Indicators API. It uses JSONP so the static GitHub Pages website can request the public API without a server-side proxy. World Bank API access does not require an API key.

Official indicator: https://data.worldbank.org/indicator/SP.POP.TOTL

API documentation: https://datahelpdesk.worldbank.org/knowledgebase/articles/898581-api-basic-call-structures

The dashboard selects the latest year with broad country coverage. Different countries can have different latest observation years, so the selected end year is shown in the interface. Regional totals are computed from country observations; World Bank aggregate rows are excluded from country sums to avoid double counting.

## Run locally

Open `index.html` in a modern browser with internet access. Chart.js, Google Fonts and the World Bank API are loaded online.

## Hosting

This project is hosted as a separate folder under the SpaceScope GitHub Pages repository at `population-atlas/`.
