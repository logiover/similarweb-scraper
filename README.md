# Similarweb Scraper — Website Traffic, Rankings & Analytics Data (No API)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/similarweb-scraper)
[![Run on Apify](https://img.shields.io/badge/▶️_Run_on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/similarweb-scraper)
![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)
![No login](https://img.shields.io/badge/No%20login-required-2ea44f)
![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

> ### ▶️ [Run Similarweb Scraper on Apify →](https://apify.com/logiover/similarweb-scraper)
> Add a domain or a category, click **Try for free**, and get website traffic, rankings and engagement metrics as a clean dataset.

**Similarweb Scraper** is a **website traffic checker** and **Similarweb data scraper** that turns Similarweb's public data into an analysis-ready dataset. It runs in **two modes**: a high-volume **ranking mode** that pulls the public **Top Websites** lists for any category or country (50 sites per list), and an **enrichment mode** that returns a full per-domain traffic snapshot — **total visits, global / country / category rank, bounce rate, pages per visit, visit duration, top traffic sources and top countries**. Use either mode, or both in a single run. **No login, no cookies, no API key.**

Built for **competitor traffic analysis, market mapping and SEO benchmarking**, ranking mode can return **1,000+ ranked sites in one run** (all top categories, plus countries), while enrichment mode returns one detailed record per domain you supply. Export everything to JSON, CSV, Excel, XML or JSONL.

---

## 📋 What you get (output fields)

### Ranking mode — one row per ranked site

| Field | Description |
|-------|-------------|
| `rank` / `rankNum` | Rank within the Top Websites list |
| `domain` | Ranked site's domain |
| `category` | Category label shown for the site |
| `rankChange` / `rankChangeNum` | Rank movement vs. the previous period |
| `avgVisitDuration` / `avgVisitDurationSec` | Average visit duration |
| `pagesPerVisit` / `pagesPerVisitNum` | Pages per visit |
| `bounceRate` / `bounceRateNum` | Bounce rate |
| `listCategory` / `listCountry` | Category / country slug of the list scraped |
| `listUrl` / `websiteUrl` | Source list URL / the ranked site's URL |
| `scrapedAt` | Scrape timestamp (ISO 8601) |

### Enrichment mode — one full record per domain

| Field | Description |
|-------|-------------|
| `domain` | Domain looked up |
| `totalVisits` / `totalVisitsNum` | Total monthly visits |
| `globalRank` / `globalRankNum` | Global Similarweb rank |
| `countryRank` / `countryRankNum` / `countryRankCountry` | Country rank and the country it applies to |
| `categoryRank` / `category` | Category rank and category label |
| `bounceRate` / `pagesPerVisit` / `avgVisitDuration` | Engagement metrics |
| `topTrafficSource` / `topTrafficSourceShare` | Leading traffic source and its share |
| `trafficSources` | Full traffic-source breakdown (Direct, Organic Search, Referrals, Social, Paid…) |
| `topCountries` | Top countries with share and change per country |
| `dataPeriod` | The month/period the analytics reflect |
| `scrapedAt` | Scrape timestamp (ISO 8601) |

> Numeric `…Num` / `…Sec` fields hold the values as real numbers for easy sorting and math.

## 💡 Use cases

- **Competitor traffic analysis** — pull total visits, ranks and engagement for any competitor domain.
- **Market & niche research** — scrape an entire category's Top Websites list to map every player in a vertical.
- **SEO & content benchmarking** — compare bounce rate, pages per visit and visit duration across sites.
- **Lead & prospect lists** — build a ranked dataset of the top sites per country or category.
- **Traffic-source insight** — see each domain's leading traffic source, full source breakdown and top countries.
- **Analytics products & dashboards** — feed fresh, ranked website datasets into your own BI tool or model.
- **Trend tracking** — schedule runs and diff ranks and visits over time to spot rising and falling sites.

## 🚀 Quick start

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/similarweb-scraper](https://apify.com/logiover/similarweb-scraper)**
2. Click **Try for free**. Leaving everything empty runs ranking mode on the global Top Websites list plus the biggest categories, so an empty run still returns real traffic data.
3. Set `categories` / `countries` (or `global`) for ranking mode, and/or add `domains` for enrichment mode. Keep the default US residential proxy.
4. Open the **Output** tab and export to **JSON, CSV, Excel, XML or JSONL**.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/similarweb-scraper --input '{
  "domains": ["apify.com", "github.com", "shopify.com"]
}'
```

### 3. API / curl (run and get results in one call)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~similarweb-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["e-commerce-and-shopping"],
    "maxResults": 50
  }'
```

### 4. apify-client (JavaScript)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/similarweb-scraper').call({
  domains: ['apify.com', 'nytimes.com', 'shopify.com'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const site of items) {
  console.log(`${site.domain}: ${site.totalVisits} visits, rank ${site.globalRank}`);
}
```

### 5. apify-client (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/similarweb-scraper").call(run_input={
    "categories": ["finance"],
    "countries": ["united-states"],
    "maxResults": 100,
})

for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row.get("rank"), row.get("domain"), row.get("bounceRate"))
```

## 📥 Input

Use ranking mode, enrichment mode, or both in a single run. All fields are optional — an empty input runs ranking mode on the global list plus top categories.

| Field | Type | Description |
|-------|------|-------------|
| `categories` | array | **Ranking mode.** Category slugs (`e-commerce-and-shopping`, `finance`, `news-and-media`, `games`, `ai-chatbots-and-tools`…). 50 sites each. Empty + no countries scrapes ALL top categories (1,000+ sites). |
| `countries` | array | **Ranking mode.** Country slugs (`united-states`, `germany`, `united-kingdom`, `japan`, `turkey`…). 50 sites each. |
| `global` | boolean | **Ranking mode.** Also scrape the global Top 50 list. |
| `maxResults` | integer | Cap total output records (`0` = no cap). Useful for large all-category runs. |
| `domains` | array | **Enrichment mode.** Domains to look up individually. One full-analytics record per domain. Protocol and `www` are stripped automatically. |
| `concurrency` | integer | Parallel workers for enrichment (1–10). Higher finishes large lists faster but uses more memory. |
| `proxyConfiguration` | object | Apify Proxy. **US residential is required and set by default.** |

**Example — ranking mode (one category)**

```json
{ "categories": ["e-commerce-and-shopping"] }
```

**Example — all top categories, capped (market map)**

```json
{ "global": true, "maxResults": 2000 }
```

**Example — enrichment mode (per-domain analytics)**

```json
{ "domains": ["apify.com", "github.com", "shopify.com"] }
```

> Combined country + category lists are limited by Similarweb to ~5 rows on the free pages; single-category and single-country lists return the full 50.

## 📤 Output

Ranking mode writes one row per ranked site; enrichment mode writes one full analytics record per domain. Both export to JSON, CSV, Excel, XML or JSONL.

**Sample — ranking mode**

```json
{
  "rank": "3",
  "rankNum": 3,
  "domain": "amazon.com",
  "category": "eCommerce & Shopping",
  "rankChange": "+1",
  "avgVisitDuration": "00:07:14",
  "pagesPerVisit": "9.31",
  "bounceRate": "34.12%",
  "listCategory": "e-commerce-and-shopping",
  "listCountry": null,
  "listUrl": "https://www.similarweb.com/top-websites/e-commerce-and-shopping/",
  "websiteUrl": "https://amazon.com",
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

**Sample — enrichment mode (trimmed)**

```json
{
  "domain": "apify.com",
  "totalVisits": "4.1M",
  "totalVisitsNum": 4100000,
  "globalRank": "#8,929",
  "countryRank": "#9,123",
  "countryRankCountry": "United States",
  "categoryRank": "#268",
  "category": "Computers Electronics and Technology > Programming and Developer Software",
  "bounceRate": "36.35%",
  "pagesPerVisit": "8.04",
  "avgVisitDuration": "00:04:52",
  "topTrafficSource": "Direct",
  "topTrafficSourceShare": "48.7%",
  "trafficSources": { "Direct": "48.7%", "Organic Search": "39.2%", "Referrals": "…" },
  "topCountries": [ { "country": "United States", "share": "22.1%", "change": "+0.4%" } ],
  "dataPeriod": "April 2026",
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — refresh competitor and market datasets daily or weekly with **Apify Schedules**.
- **Webhooks** — trigger the next step of your pipeline the moment a run finishes.
- **Google Sheets / S3** — export traffic data to Google Sheets or Amazon S3 for reporting.
- **Zapier / Make / n8n / Pipedream** — route ranked website data into your dashboards, database or alerts.
- **REST API** — automate runs and pull data via the [Apify API](https://docs.apify.com/api/v2).

## 📦 Export formats

Download any run's dataset as **CSV, JSON, JSONL, Excel (XLSX) or XML**, or pull it via the Apify API. One-click export from the **Output** tab.

## ❓ FAQ

### Do I need a Similarweb login or API key?
No. Both modes read public Similarweb pages — no account, cookies or developer key required, only an Apify account.

### Is this a Similarweb API alternative?
Yes. It reads Similarweb's public pages directly, so you get traffic, ranks and analytics without the official Similarweb API, a paid plan or a developer key.

### How do I get total visits and traffic sources for a domain?
Add the domain to the `domains` field to run enrichment mode, which returns total visits, global / country / category ranks, bounce rate, the leading traffic source, the full source breakdown and top countries.

### How do I scrape the top websites in a category or country?
Use ranking mode with category slugs like `finance` or country slugs like `united-states` to pull the public Top Websites list, 50 sites per list.

### How many records can I get in one run?
Ranking mode returns up to 50 per list; scraping all top categories yields 1,000+ records, and adding countries multiplies that. Enrichment mode returns one detailed record per domain. Use `maxResults` to cap a run.

### Why is there no total-visits number in ranking mode?
Similarweb's public Top Websites table shows rank, category, rank change, average visit duration, pages per visit and bounce rate — but no numeric visit count. To get total visits for a site, run it through enrichment mode.

### Why are US residential proxies required?
Similarweb serves data reliably to US residential IPs. The default US residential proxy configuration handles this for you, so you don't have to configure anything.

### How do I export Similarweb traffic data to CSV or JSON?
Run the Actor, then download the dataset as CSV, JSON, Excel, XML or JSONL from the run page — or pull it via the Apify API for your own pipeline.

### Is scraping Similarweb legal?
The Actor collects only publicly available data. You are responsible for complying with Similarweb's Terms and applicable laws. It is not affiliated with or endorsed by Similarweb.

### How much does it cost?
It uses a pay-per-result model — you pay for the records you extract. Start on the free tier, then scale. See the **Pricing** tab on the [Apify page](https://apify.com/logiover/similarweb-scraper).

## 🔗 Related actors by logiover

- **[Shopify Competitor Spy](https://apify.com/logiover/shopify-competitor-spy)** — reverse-engineer a Shopify competitor's catalog, prices and new drops.
- **[Sitemap to URL Crawler](https://apify.com/logiover/sitemap-to-url-crawler)** — turn any site's sitemap into a complete URL list for SEO audits and RAG.

Browse the full suite of 180+ scrapers at **[apify.com/logiover](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains usage docs, not the Actor's source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/similarweb-scraper

Released under the [MIT License](LICENSE) · © 2026 logiover · Not affiliated with or endorsed by Similarweb.
