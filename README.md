<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=argos-scraper"><img src="images/banner.png" alt="Argos Scraper API by Piloterr – scrape Argos data as JSON" width="100%"></a>
</p>

# Argos Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=argos-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Argos Scraper API** lets you extract public data from Argos as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Argos Product API** — Read one Argos UK product by id or URL: price in pounds, brand, rating, images, highlights and breadcrumbs.
- **Argos Search API** — Search the Argos UK shop by keyword or URL and get products with prices in pounds, ratings and pages.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Argos Product API](#argos-product-api) | `/v2/argos/product` | 200 | Read one Argos UK product by id or URL |
| [Argos Search API](#argos-search-api) | `/v2/argos/search` | 200 | Search the Argos UK shop by keyword or URL and get products with prices in pounds, ratings and pages. |

## Table of contents

- [How it works](#how-it-works)
- [Argos Product API](#argos-product-api)
- [Argos Search API](#argos-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=argos-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Argos Product API

Read one Argos UK product by id or URL: price in pounds, brand, rating, images, highlights and breadcrumbs.

`GET | POST https://api.piloterr.com/v2/argos/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Argos product id (5 to 10 digits) or product URL. |
| `return_page_source` | boolean | — | When true, returns the page HTML in result instead of parsed JSON. Default false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/argos/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "9637285",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ArgosProduct = {
  id?: string;
  url?: string;
  brand?: string;
  image?: string;
  price?: number;
  title?: string;
  images?: string[];
  rating?: number;
  seller?: string;
  currency?: string;
  condition?: string;
  highlights?: string[];
  breadcrumbs?: {
    url?: string;
    name?: string;
  }[];
  description?: string;
  review_count?: number;
  price_display?: string;
  shipping_price?: number;
};

const params = new URLSearchParams({
  "query": "9637285",
});

const response = await fetch(`https://api.piloterr.com/v2/argos/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ArgosProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/argos/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "9637285"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "9637285",
  "url": "https://www.argos.co.uk/product/9637285",
  "brand": "Lenovo",
  "image": "https://media.4rgos.it/i/Argos/9637285_R_Z001A",
  "price": 369,
  "title": "Lenovo IdeaPad Slim3 15in 4GB 128GB Laptop",
  "images": [
    "https://media.4rgos.it/i/Argos/9637285_R_Z001A",
    "https://media.4rgos.it/i/Argos/9637285_R_Z002A"
  ],
  "rating": 4.67,
  "seller": "example",
  "currency": "GBP",
  "condition": "new",
  "highlights": [
    "This product is supplied without a charging adaptor.",
    "This product supports PD fast charging (harmonised fast charging)."
  ],
  "breadcrumbs": [
    {
      "url": "https://www.argos.co.uk/browse/technology/c:29949/",
      "name": "Technology"
    },
    {
      "url": "https://www.argos.co.uk/browse/technology/laptops-and-pcs/c:29953/",
      "name": "Laptops and PCs"
    }
  ],
  "description": "This product is supplied without a charging adaptor.; This product supports PD fast charging (harmonised fast charging).; The required ou…",
  "review_count": 3,
  "price_display": "£369.00",
  "shipping_price": 4.95
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Argos product id. |
| `url` | string | Product page URL. |
| `brand` | string | Brand name, or null. |
| `image` | string | Main image URL, or null. |
| `price` | integer | Current price in pounds. |
| `title` | string | Product title. |
| `images` | string[] | All photo URLs of the product gallery, or an empty list. |
| `rating` | number | Average rating, or null. |
| `seller` | string | Seller named by the page, or null. |
| `currency` | string | Currency code of the price. |
| `condition` | string | new, used, refurbished, damaged or null. |
| `highlights` | string[] | Bullet points of the description block. |
| `breadcrumbs[]` | object[] | Category path: name and url, the url can be null. |
| `breadcrumbs[].url` | string |  |
| `breadcrumbs[].name` | string |  |
| `description` | string | Product description, or null. |
| `review_count` | integer | Number of reviews, or null. |
| `price_display` | string | Price as shown, for example £369.00. |
| `shipping_price` | number | Delivery price in pounds, or null. |

## Argos Search API

Search the Argos UK shop by keyword or URL and get products with prices in pounds, ratings and pages.

`GET | POST https://api.piloterr.com/v2/argos/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or Argos UK search URL. |
| `page` | number | — | Page number, from 1. |
| `return_page_source` | boolean | — | When true, the response is the raw HTML in a result field. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/argos/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "laptop",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ArgosSearch = {
  results?: {
    id?: string;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    rating?: number;
    currency?: string;
    delivery?: string;
    review_count?: number;
    price_display?: string;
    special_offer?: unknown;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "laptop",
});

const response = await fetch(`https://api.piloterr.com/v2/argos/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ArgosSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/argos/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "laptop"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "9637285",
      "url": "https://www.argos.co.uk/product/9637285",
      "image": "https://media.4rgos.it/s/Argos/9637285_R_SET/1?w=540&h=540&qlt=75&fmt=webp",
      "price": 369,
      "title": "Lenovo IdeaPad Slim3 15in 4GB 128GB Laptop",
      "rating": 4.67,
      "currency": "GBP",
      "delivery": "Free collection or standard delivery",
      "review_count": 3,
      "price_display": "£369.00",
      "special_offer": null
    }
  ],
  "pagination": {
    "next": "https://www.argos.co.uk/search/laptop/opt/page:2/",
    "page": 1,
    "per_page": 60,
    "total_pages": 8,
    "total_results": 449
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Products: id, title, url, image, price, price_display, currency, rating, review_count, delivery, special_offer. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].rating` | number |  |
| `results[].currency` | string |  |
| `results[].delivery` | string |  |
| `results[].review_count` | integer |  |
| `results[].price_display` | string |  |
| `results[].special_offer` | null |  |
| `pagination` | object | page, per_page, total_results, total_pages and next, the URL of the next page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Argos plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=argos-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Argos?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/argos/product` **200**, `/v2/argos/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=argos-scraper) for plans.

### What data does the Argos API return?

Each endpoint returns structured JSON: **Argos Product** — `id`, `url`, `brand`, `image`, `price`, `title`; **Argos Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate Argos results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=argos-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=argos-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=argos-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=argos-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Argos is a trademark of its respective owner. This repository is not affiliated with or endorsed by Argos. Examples are released under the MIT license.</sub>
