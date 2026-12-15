# Bing News API for Python

![Bing News in Python](assets/header.png)

Search Bing News in Python and save the results to CSV: articles for any keyword or news section, in 40 countries and languages, with the publisher's direct URL, source, exact publication date, image, description and the full article text. You can also run it on a schedule and get a Telegram alert for each new article.

Microsoft retired the Bing News Search API in August 2025. This script gets the same kind of data through the [Bing News Scraper](https://apify.com/data_xplorer/bing-news-scraper?fpr=6vi1cs) Actor on Apify. The Actor is written in Rust: 30 articles come back in a few seconds, and a whole news section of about 400 articles in under 10 seconds.

> Click **Watch > Custom > Releases** at the top of this page to be notified when the Actor gets new features. See the [changelog](CHANGELOG.md).

## What you can do

| Task | Command |
| --- | --- |
| Latest news for keywords | `python bing_news.py openai nvidia --timeframe 1d` |
| News in another country and language | `python bing_news.py "voiture électrique" --market fr-FR` |
| A whole news section | `python bing_news.py --topics BUSINESS TECHNOLOGY --market en-GB --max 0` |
| News from one site | `python bing_news.py "bitcoin site:reuters.com"` |
| Full article text, for analysis or an LLM | `python bing_news.py openai --full-text` |
| Alert for each new article (brand monitoring) | `python bing_news.py "your brand" --timeframe 1h --alert` |

## Quick start

You need Python 3.9+ and an [Apify](https://apify.com?fpr=6vi1cs) account (the free plan includes monthly credits).

```bash
git clone https://github.com/dataxplore19/bing-news-api-python.git
cd bing-news-api-python
pip install -r requirements.txt
export APIFY_TOKEN="your_apify_token"
python bing_news.py openai --timeframe 1d --max 10
```

Console:

```
10 articles found
10 new articles added to bing_news.csv (0 already there)
```

`bing_news.csv`:

```csv
keyword,publishedAt,source,title,url,description,image,fullText
openai,2026-12-14T11:00:00+00:00,Bloomberg,OpenAI Will Let Users Control Computers by Voice at Human Speed,https://www.bloomberg.com/news/articles/2026-12-14/...,...,...,
```

## Options

- `keywords`: one or more search terms. Bing operators work inside a keyword (`"exact phrase"`, `site:reuters.com`, `-excluded`, `OR`).
- `--topics`: Bing News sections: `TOP`, `WORLD`, `NATION` (the section of the chosen country), `BUSINESS`, `TECHNOLOGY`, `SCIENCE`, `ENTERTAINMENT`, `SPORTS`, `POLITICS`, `HEALTH`, `LIFESTYLE`, `LOCAL`. Not every section exists in every country.
- `--timeframe`: `1h`, `1d` (default), `7d`, `30d` or `all`.
- `--from` / `--to`: a date range (`YYYY-MM-DD`) instead of `--timeframe`. Bing News mostly keeps the last weeks of news.
- `--market`: country and language, such as `en-US`, `en-GB`, `en-IN`, `fr-FR`, `de-DE`, `es-ES`, `pt-BR`, `ja-JP`. 40 editions are supported.
- `--max`: maximum articles per keyword or section (default 100, `0` for everything). Above about 200, the Actor runs extra searches and merges them without duplicates.
- `--full-descriptions`: the publisher's own description instead of Bing's extract.
- `--full-text`: adds the full text of each article (`fullText`).
- `--alert`: sends each new article to Telegram (or prints it). The first run only fills the CSV; the next runs alert on what is new.

Telegram alerts need two environment variables:

```bash
export TELEGRAM_TOKEN="your_bot_token"
export TELEGRAM_CHAT_ID="your_chat_id"
```

## Data returned for each article

| Field | Content |
| --- | --- |
| `title` | Headline |
| `url` | The publisher's own article URL |
| `source` | Publisher name |
| `publishedAt` | Publication date, ISO 8601 in UTC (for sections, computed from "3h ago", to the minute) |
| `description` | Bing's extract, or the publisher's description with `--full-descriptions` |
| `image` | Main image URL |
| `fullText` | Full article text, with `--full-text` |

Results append to the CSV and are de-duplicated by URL, so you can run the script as often as you like.

## Run it on a schedule

Brand monitoring with cron, every hour:

```bash
0 * * * * cd /path/to/bing-news-api-python && APIFY_TOKEN=your_apify_token /usr/bin/python3 bing_news.py "your brand" --timeframe 1h --alert
```

## Use the data in pandas or with an LLM

```python
import pandas as pd

df = pd.read_csv("bing_news.csv", parse_dates=["publishedAt"])
print(df.groupby("source").size().sort_values(ascending=False).head(10))

texts = df["fullText"].dropna().tolist()   # for a summarizer, a sentiment model or an LLM
```

## Instant API, without the script

The Actor also answers as a web API (Server mode): one HTTP request, the articles in the response, in a few seconds.

```bash
curl "https://data-xplorer--bing-news-scraper.apify.actor/search?keyword=bitcoin&timeframe=1d&maxArticles=20" \
  -H "Authorization: Bearer $APIFY_TOKEN"
```

Routes: `/search?keyword=...` (up to 5 keywords), `/topic?topic=BUSINESS` (up to 3 sections), `POST /` with any run input. Same fields as the script: `market`, `maxArticles`, `extractFullText`...

## Other tools

Need Google News too? See [google-news-api-python](https://github.com/dataxplore19/google-news-api-python).

## FAQ

### Is there an official Bing News API?

Not any more. Microsoft retired the Bing Search APIs, including Bing News Search, in August 2025. The options left are the Bing News RSS feed (10 items per page, a short extract, no sections), paid news APIs with their own sources, or a scraper that reads Bing News itself, like the one used here.

### How do I get more than 200 results?

Set `--max` above 200 (or `0`). The Actor runs extra searches (newest first, shorter periods) and merges the results.

### Are the URLs Bing redirect links?

No. `url` is always the publisher's own page.

### Can I get the full text of the articles?

Yes, with `--full-text`. The text is read from the publisher's page. Some paywalled sites only give the first paragraphs.

### Can an AI agent use it?

Yes. See [AGENTS.md](AGENTS.md). The Actor is also available to AI assistants through the [Apify MCP server](https://mcp.apify.com).

## Disclosure

I am the author of the Bing News Scraper Actor used by this script. Links to apify.com in this repository are referral links: if you create an Apify account through them, I may earn a commission at no cost to you.

## License

MIT
