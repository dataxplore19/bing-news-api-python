# Changelog

Changes of the [Bing News Scraper](https://apify.com/data_xplorer/bing-news-scraper?fpr=6vi1cs) Actor used by this script.

## 2026-12-15 / v0.1
- 🚀 **First release**, written in Rust for speed: 30 articles with images in about 3 seconds, a whole news section (about 400 articles) in under 10 seconds
- 🔎 Keywords with Bing operators, news sections, and any Bing News page link
- 🌍 40 countries and languages
- 📅 Time period or exact dates
- 📈 More than one search can give: extra searches merged without duplicates
- 🌐 Instant Bing News API (Server mode): `/search?keyword=...` and `/topic?topic=...`
- 🔗 Direct publisher links, images, descriptions and free full text
