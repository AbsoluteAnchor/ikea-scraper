[Ikea Scraper](https://apify.com/fortuitous_pirate/ikea-scraper?fpr=data)

# IKEA Product Scraper

## Overview

Scrapes IKEA products with prices, ratings, and specifications. Supports keyword search, filters (Product Category).

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes ratings and review data
- Captures pricing information
- Control output volume with configurable result limits

## Use Cases

- **Monitor** - Monitor competitor pricing and product availability
- **Track** - Track MAP (Minimum Advertised Price) compliance
- **Build** - Build product catalogs for comparison shopping
- **Analyze** - Analyze product assortment and inventory trends

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `category` | string | Product category to scrape | `furniture` |
| `searchQuery` | string | Search for specific products | `` |
| `maxItems` | integer | Maximum number of products to scrape | `100` |
| `country` | string | IKEA country site to scrape | `us` |
| `proxyConfiguration` | object | Proxy configuration for bypassing rate limits | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "name": "IKEA Product Sample Item",
  "price": 29.99,
  "rating": 4.5,
  "category": "Standard",
  "description": "Detailed description of the item...",
  "url": "https://example.com/item/12345"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [IKEA Product Scraper](https://apify.com/fortuitous_pirate/ikea-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~ikea-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/ikea-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect IKEA Product Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration