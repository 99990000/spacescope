# SpaceScope

**An Interactive Dashboard on Global Space Missions, Launch Trends and Mission Success**

SpaceScope is a responsive web dashboard for exploring orbital and deep-space launch activity, mission outcomes, launch-provider geography, payload counts and upcoming launches.

## Live dashboard

https://99990000.github.io/spacescope/

## Dashboard features

- Historical launch attempts by year, with success and failure breakdowns.
- Launch activity by GCAT launch-provider state/entity.
- Success rates by decade.
- Payload counts reaching orbit.
- Interactive From Year / To Year controls.
- Launch-provider dropdown and partial-name search.
- Recent and upcoming launch feeds from Launch Library 2.

## Historical data

The historical data is bundled in `launches_by_country_year.csv` and served from the same GitHub Pages site as the dashboard. This avoids a third-party browser request for core historical metrics.

The file aggregates **7,416 orbital and deep-space launch attempts** from 4 October 1957 through 27 October 2026 into 424 year-by-launch-provider-state/entity rows. It contains attempts, successes, failures, payloads, catalogued objects and deep-space launch counts. The calendar year 2026 is partial.

The launch archive is based on Jonathan McDowell's **General Catalog of Artificial Space Objects (GCAT)** and was compiled by Tristan Hotham. See the [source repository and methodology](https://github.com/Tristan-Hotham/rocket-launches), the [GCAT catalogue](https://planet4589.org/space/gcat/), and the [associated Zenodo publication](https://doi.org/10.5281/zenodo.23857612).

**Attribution:** Jonathan C. McDowell, GCAT (CC BY 4.0); archive compilation by Tristan Hotham (2026). Historical success/failure classifications follow GCAT's launch outcome definitions. The launch-provider state/entity is not necessarily the payload owner or launch-site country.

## Live launch feed

Recent and upcoming individual launches are requested separately from [The Space Devs — Launch Library 2](https://thespacedevs.com/llapi). API availability and unauthenticated request limits may affect those live sections; the historical charts continue to work from the bundled CSV.

## Run locally

Open `index.html` in a modern browser. An internet connection is needed for Chart.js, Google Fonts and the Launch Library 2 live feed. The historical metrics load from the local CSV file.

## Deploy with GitHub Pages

1. Open this repository on GitHub.
2. Select **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then click **Save**.
5. The public site is https://99990000.github.io/spacescope/.

## Technology

- HTML, CSS and vanilla JavaScript
- Chart.js
- GitHub Pages
- GCAT-derived historical launch archive
- Launch Library 2 live feed
