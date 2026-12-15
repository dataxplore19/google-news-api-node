# Changelog

Updates to the [Google News Scraper](https://apify.com/data_xplorer/google-news-scraper-fast?fpr=6vi1cs) Actor used by this repository. Click **Watch > Custom > Releases** at the top of the page to be notified of new ones.

## Actor v3.5 (2026-12-15)

- Faster images and descriptions: article pages are now read directly first, with your proxy as a fallback for the sites that refuse it, so a slow proxy address no longer slows the whole run. If you choose a proxy country, pages are still read through that country first.
- Fewer missing images: article links that Google briefly refuses to resolve are retried once at the end of the batch.
- Logs: the number of date windows shown at the end of a keyword is now exact.
- No change to the input, the output or this repository's scripts.

## Actor v3.4 (2026-12-02)

- Server mode: faster shutdown when the server is no longer in use.

## Actor v3.3 (2026-12-02)

- New: instant Google News API. Call `https://data-xplorer--google-news-scraper-fast.apify.actor/search?keyword=bitcoin` (or `/topic?topic=BUSINESS`) with your Apify token in the `Authorization: Bearer` header and get the articles directly in the JSON response, usually in 1 to 5 seconds, with no run to start and no dataset to read.
- Same options as a run (`timeframe` or `dateFrom`/`dateTo`, `region_language`, `maxArticles`, `decodeUrls`, `extractFullText`...), up to 500 articles per keyword and 1,000 per request. Images are off by default in the API (`extractImages=true` to add them).
- Regular runs, and this repository's scripts, are unchanged.

## Actor v3.2 (2026-11-18)

- Faster runs: a news site that answers slowly now gets 20 seconds at most, then the article is returned with what was found.
- More images: when an article page has no preview image tag, its main photo is used instead.
- No more timeouts: when a run is about to reach its time limit, it stops cleanly, keeps every article already saved and ends as succeeded.
- Cleaner `fullText`: promotional lines at the end of articles ("Learn more about...", "Join today") are removed.
- No change to the input or the output: nothing to update in your code.

## Actor v3.1 (2026-11-13)

- Full article text: set `extractFullText` (`--full-text` in the script) to get a `fullText` field with the body of each article.
- Custom date ranges: `dateFrom` and `dateTo` (`--from` / `--to`) search any period instead of a fixed timeframe.
- More than 100 articles per keyword: above 100, the search is split into smaller date windows and merged.
- No more duplicates on large runs: articles found through several windows are returned once.
