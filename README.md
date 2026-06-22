[Gfsstore Discovery Scraper](https://apify.com/getdataforme/gfsstore-discovery-scraper?fpr=data)

## Introduction

The Gfsstore Discovery Scraper is a powerful tool designed to extract detailed product information from the Gfsstore website. This actor is ideal for businesses and researchers looking to gather comprehensive data on products, including pricing, availability, and detailed descriptions, directly from the source.

## Features

- **Comprehensive Data Extraction**: Scrapes detailed product information including names, prices, descriptions, and more.
- **High Data Quality**: Ensures accurate and up-to-date information by using reliable proxy configurations.
- **Customizable Search**: Allows users to specify search queries and limit the number of items to scrape.
- **Efficient Performance**: Optimized for speed and efficiency, handling large datasets with ease.
- **Proxy Support**: Utilizes Apify's residential proxies to avoid IP bans and ensure continuous scraping.
- **Scalable**: Capable of handling large-scale data extraction tasks for extensive research and analysis.
- **User-Friendly**: Simple setup and configuration process, making it accessible for users of all technical levels.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `searchQuery` | String | Yes | Enter the search keywords to find relevant products. | "mens" |
| `maxItems` | Integer | No | Maximum number of items to scrape. | 100 |
| `proxyConfiguration` | Object | No | Specifies proxy servers to hide the scraper's origin, using Apify's proxies. | See below |

### Example Proxy Configuration

```
{
  "useApifyProxy": true,
  "apifyProxyGroups": ["RESIDENTIAL"]
}
```

## Example Usage

### Example Input

```
{
  "searchQuery": "straw",
  "maxItems": 50,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

### Example Output

```
[
  {
    "item_number": "8590741",
    "gtm_tracking_number": "8590741920",
    "product_name": "Wrapped Straws",
    "product_url": "https://gfsstore.com/products/859074/",
    "primary_image_url": "https://gfsstore.com/wp-content/uploads/2025/12/859074-PKG-6-1765660516-300x300.jpg",
    "rating": 27,
    "price": 6.49,
    "price_unit": "EA (box)",
    "search_query": "straw",
    "page": 1,
    "source": "gfsstore",
    "scraped_at": "2026-04-19T11:40:56.233Z",
    "brand": "Gordon Choice",
    "description": "Straws, Jumbo, 7.75 Inch, Plastic, Translucent, Paper-Wrapped, Polypropylene, 500 Ct Box",
    "category": "Straws, Napkins & Dispensers",
    "department": "Disposables",
    "upcs": ["093901859075", "400085907414"],
    "storage_type": "Dry",
    "product_size": "1",
    "score": 4657.049,
    "store_location_id": "192"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data for market trends and consumer preferences.
- **Competitive Intelligence**: Monitor competitor pricing and product offerings.
- **Price Monitoring**: Track price changes and discounts over time.
- **Content Aggregation**: Collect product information for content creation and aggregation.
- **Academic Research**: Use for data collection in research studies.
- **Business Automation**: Automate data collection for inventory and sales analysis.

## Installation and Usage

1. Search for "Gfsstore Discovery Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains detailed product information such as `item_number`, `product_name`, `price`, `description`, and more. This structured format allows for easy integration with other data processing tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!