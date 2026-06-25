[Gumtree Com Listing Scraper](https://apify.com/sync-network/gumtree-com-listing-scraper?fpr=data)

Extract classified listings from Gumtree with customizable search filters and automated pagination.

## 🌟 Features

- **Smart Search** — Filter by keywords, location, distance, and price range
- **Date Filtering** — Target listings from specific timeframes (last hour, last week, etc.)
- **Automated Pagination** — Navigate multiple pages automatically
- **Hybrid Scraping** — Uses HTTP for fast initial requests, Playwright with anti-detection for deeper scraping
- **Rate Limit Safe** — Configurable throttling to avoid overloading servers

## 📊 Output

Each listing includes:

| Field | Description |
| --- | --- |
| `image` | Main image URL |
| `title` | Listing title |
| `description` | Item description |
| `price` | Listed price |
| `location` | Geographic location |
| `url` | Direct link to listing |

## 🚀 Quick Start

### Input Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `url` | Starting URL | Gumtree For Sale section |
| `maxItems` | Maximum listings to scrape | 100 |
| `search` | Search keywords | - |
| `location` | City or region | - |
| `distance` | Search radius | - |
| `minPrice` | Minimum price filter | - |
| `maxPrice` | Maximum price filter | - |
| `datePosted` | Timeframe filter | - |

### Example Use Cases

- **Price Comparison** — Track item prices over time
- **Market Research** — Analyze listing trends and popular items
- **Deal Hunting** — Find items below market value
- **Data Collection** — Build datasets for analysis

## ⚙️ How It Works

1. **HTTP Phase** — Fast scraping for first 30 items using standard requests
2. **Playwright Phase** — For larger scrapes, switches to browser-based scraping with anti-detection
3. **Smart Pagination** — Automatically navigates through result pages
4. **Data Extraction** — Parses HTML and extracts structured listing data

## 📝 Notes

- Results limited to available listings at time of scraping
- Output varies based on search criteria and website availability
- Rate limiting implemented to respect Gumtree's servers
- Suitable for research, price monitoring, and data collection