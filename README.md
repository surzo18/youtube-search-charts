# YouTube search and charts

A JavaScript project from 2019 that combines YouTube search with a Chart.js view of locally stored search activity.

![Search interface and chart](preview.png)

## Project status

This is an educational snapshot. The original API key no longer works. The screenshot above shows the original interface without requiring a live connection.

## How it fits together

- [main.js](js/main.js) connects the page, API client and chart.
- [youtubeApi.js](js/youtubeApi.js) contains the original YouTube API integration.
- [chartRunner.js](js/chartRunner.js) sorts local storage entries by count and selects the top five.
- [index.html](index.html) loads Chart.js locally and several UI dependencies from external CDNs.

## Inspect the interface locally

With npm and Python 3 available, run these commands from the repository root:

```sh
npm ci
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000). Live search requires a working YouTube Data API configuration. Keep any local configuration out of commits. The original project does not include automated tests.

## Authors

* **Adrián Mindek** · [surzo18](https://github.com/surzo18)

## License

Free for use and sharing.
