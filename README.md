# YouTube search and charts

A JavaScript project from 2019 that combines YouTube search with a Chart.js view of locally stored search activity.

![Search interface and chart](preview.png)

## Project status

This is an educational snapshot. The public version runs in demo mode. Enter search terms, then open the chart to see the five most frequent terms stored in your browser. Live YouTube requests are disabled.

## How it fits together

- [main.js](js/main.js) connects the page, API client and chart.
- [youtubeApi.js](js/youtubeApi.js) contains the original YouTube API integration.
- [chartRunner.js](js/chartRunner.js) sorts local storage entries by count and selects the top five.
- [index.html](index.html) loads Chart.js locally and several UI dependencies from external CDNs.

## Inspect the interface locally

Run these commands from the repository root with npm and Python 3 installed.

```sh
npm ci
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000). Use sample queries. Clear site data to reset the chart. The page loads third-party styling and UI scripts from CDNs.

## Authors

* **Adrián Mindek** · [surzo18](https://github.com/surzo18)

## License

Free for use and sharing.
