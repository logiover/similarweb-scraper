# Similarweb Scraper — REST API & curl examples

Call the [Similarweb Scraper](https://apify.com/logiover/similarweb-scraper) Actor over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from the [Apify Console](https://console.apify.com/account/integrations).

## Ranking mode — run and get items in one call

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~similarweb-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["e-commerce-and-shopping"],
    "maxResults": 50
  }'
```

## Enrichment mode — per-domain analytics

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~similarweb-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "domains": ["apify.com", "nytimes.com", "shopify.com"] }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~similarweb-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "categories": ["finance"], "maxResults": 50 }' \
  -o traffic.csv
```

## Start an async run (large market map)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~similarweb-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "global": true, "maxResults": 2000 }'
```

The response includes the run `id` and `defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

## Fetch the dataset later

```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"

# JSONL (streaming friendly)
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=jsonl" -o traffic.jsonl
```

See the full [Apify API reference](https://docs.apify.com/api/v2) for pagination and webhooks.
