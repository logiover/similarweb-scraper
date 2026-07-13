# Similarweb Scraper — Apify CLI examples

Run the [Similarweb Scraper](https://apify.com/logiover/similarweb-scraper) Actor from your terminal with the Apify CLI.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Run with default input (global list + top categories)

```bash
apify call logiover/similarweb-scraper
```

## Ranking mode — one category

```bash
apify call logiover/similarweb-scraper --input '{
  "categories": ["e-commerce-and-shopping"],
  "maxResults": 50
}'
```

## Ranking mode — a country + a category

```bash
apify call logiover/similarweb-scraper --input '{
  "categories": ["finance"],
  "countries": ["united-states"],
  "maxResults": 100
}'
```

## Enrichment mode — per-domain analytics

```bash
apify call logiover/similarweb-scraper --input '{
  "domains": ["apify.com", "github.com", "shopify.com"]
}'
```

## Both modes in one run

```bash
apify call logiover/similarweb-scraper --input '{
  "categories": ["ai-chatbots-and-tools"],
  "domains": ["openai.com", "anthropic.com"],
  "maxResults": 60
}'
```

## Download the results

```bash
# CSV
apify datasets get-items <DATASET_ID> --format=csv > traffic.csv

# JSON
apify datasets get-items <DATASET_ID> --format=json > traffic.json
```

The `<DATASET_ID>` (defaultDatasetId) is printed when the run finishes.
