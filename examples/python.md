# Similarweb Scraper — Python (apify-client) examples

Call the [Similarweb Scraper](https://apify.com/logiover/similarweb-scraper) Actor from Python with the official `apify-client`.

## Install

```bash
pip install apify-client
```

## Enrichment mode — traffic snapshot per domain

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/similarweb-scraper").call(run_input={
    "domains": ["apify.com", "nytimes.com", "shopify.com"],
})

for site in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(site["domain"], site.get("totalVisits"), site.get("globalRank"), site.get("topTrafficSource"))
```

## Ranking mode into pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/similarweb-scraper").call(run_input={
    "categories": ["finance"],
    "countries": ["united-states"],
    "maxResults": 100,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)

# Sort by numeric rank and show engagement
df = df.sort_values("rankNum")
print(df[["rankNum", "domain", "bounceRateNum", "pagesPerVisitNum"]].to_string(index=False))
```

## Export to CSV / Excel

```python
df.to_csv("traffic.csv", index=False)
df.to_excel("traffic.xlsx", index=False)
```

## Build a market map (all top categories, capped)

```python
run = client.actor("logiover/similarweb-scraper").call(run_input={
    "global": True,
    "maxResults": 2000,
})
rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Collected {len(rows)} ranked sites across the market")
```

See the [apify-client for Python docs](https://docs.apify.com/api/client/python/) for more.
