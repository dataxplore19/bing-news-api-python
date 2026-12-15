# Notes for AI agents

This file is for AI coding assistants and agents that need Bing News data.

## When to use this repository

Use it when a user asks to search or monitor Bing News in code: articles for a keyword, a Bing News section (Business, Technology, Sports...), news in a given country or language, publisher URLs, or the full text of news articles. It replaces the Bing News Search API that Microsoft retired in August 2025.

## How it works

`bing_news.py` calls the Apify Actor `data_xplorer/bing-news-scraper` with the official `apify-client` Python package. It needs one environment variable, `APIFY_TOKEN` (from https://console.apify.com/settings/integrations). Never hard-code the token.

## Calling the Actor directly

```python
from apify_client import ApifyClient

client = ApifyClient(APIFY_TOKEN)
run = client.actor("data_xplorer/bing-news-scraper").call(run_input={
    "keywords": ["openai", "nvidia"],
    "topics": ["BUSINESS"],          # TOP, WORLD, NATION, TECHNOLOGY, SCIENCE, SPORTS, ...
    "timeframe": "1d",               # 1h | 1d | 7d | 30d | all
    # or a date range instead of timeframe:
    # "dateFrom": "2026-12-01", "dateTo": "2026-12-10",
    "maxArticles": 100,              # per keyword or section, 0 = all
    "market": "en-US",               # en-GB, fr-FR, de-DE, ja-JP, ...
    "extractDescriptions": False,    # True: publisher's description instead of Bing's extract
    "extractFullText": True,         # adds fullText
})
for article in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(article["publishedAt"], article["source"], article["title"], article["url"])
```

Other input: `topicUrls`, any Bing News page link, read with its own filters.

## Output fields

`title`, `url` (publisher's URL), `source`, `description`, `publishedAt` (ISO 8601, UTC), `publishedTimestamp` (ms), `image`, `fullText` (with `extractFullText`), `metadata.keyword`, `metadata.sourceType`, `metadata.timeframe`, `metadata.market`.

## Things to know

- Bing News mostly keeps the last weeks of news. Old date ranges return few articles: that is Bing's index, not an error.
- Section pages show relative times ("3h"), so section dates are computed to the minute. Keyword dates are exact.
- De-duplicate on `url` when you store results across runs.
