# Similarweb Scraper — JavaScript (apify-client) examples

Call the [Similarweb Scraper](https://apify.com/logiover/similarweb-scraper) Actor from Node.js with the official `apify-client`.

## Install

```bash
npm install apify-client
```

## Enrichment mode — traffic snapshot per domain

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/similarweb-scraper').call({
  domains: ['apify.com', 'nytimes.com', 'shopify.com'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const site of items) {
  console.log(`${site.domain}: ${site.totalVisits} visits, global rank ${site.globalRank}, top source ${site.topTrafficSource}`);
}
```

## Ranking mode — top e-commerce sites, sorted

```javascript
const run = await client.actor('logiover/similarweb-scraper').call({
  categories: ['e-commerce-and-shopping'],
  maxResults: 50,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
items
  .sort((a, b) => (a.rankNum ?? 999) - (b.rankNum ?? 999))
  .forEach((s) => console.log(`#${s.rankNum} ${s.domain} — bounce ${s.bounceRate}`));
```

## Compare two competitors' engagement

```javascript
const run = await client.actor('logiover/similarweb-scraper').call({
  domains: ['stripe.com', 'paypal.com'],
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.table(items.map((s) => ({
  domain: s.domain,
  visits: s.totalVisits,
  bounce: s.bounceRate,
  pagesPerVisit: s.pagesPerVisit,
})));
```

See the [apify-client for JavaScript docs](https://docs.apify.com/api/client/js/) for more.
