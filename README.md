# SpaceScope

**An Interactive Dashboard on Global Space Missions, Launch Trends and Mission Success**

SpaceScope is a responsive, single-page web dashboard for exploring:
- Recent launch activity by year
- Mission outcome distribution and success rate
- Launch records by country and launch provider
- Upcoming launches
- A searchable, filterable mission explorer

## Run locally

Open `index.html` in a modern browser. An internet connection is required for Chart.js, Google Fonts and the live launch API.

## Deploy with GitHub Pages

1. Open this repository on GitHub.
2. Select **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then click **Save**.
5. Wait for GitHub Pages to finish publishing. The site URL should be:
   https://99990000.github.io/spacescope/

## Data source

Launch data is retrieved in the browser from [The Space Devs — Launch Library 2](https://thespacedevs.com/llapi). See the [API documentation](https://ll.thespacedevs.com/docs/).

The dashboard displays live API data when the API is reachable. If the API is temporarily unavailable and this browser has a previous successful response, it displays that cached response instead. If neither is available, metrics remain blank rather than presenting invented values.

## Notes

- Charts use [Chart.js](https://www.chartjs.org/).
- The unauthenticated public API may apply rate limits. Use the dashboard's refresh button sparingly.
- Mission and launch status reflects the status fields supplied by the data provider.
