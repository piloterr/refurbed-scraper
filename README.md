<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=refurbed-scraper"><img src="images/banner.png" alt="Refurbed Scraper API by Piloterr – scrape Refurbed data as JSON" width="100%"></a>
</p>

# Refurbed Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=refurbed-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Refurbed Scraper API** lets you extract public data from Refurbed as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Refurbed Product API** — Read one Refurbed product page by URL and get the price, reference price, condition grade, variant, brand and picture of a refurbished item.
- **Refurbed Search API** — Search refurbished products on Refurbed by keyword or search URL: title, image, price in euros, rating, badge and pagination as JSON.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Refurbed Product API](#refurbed-product-api) | `/v2/refurbed/product` | 100 | Read one Refurbed product page by URL and get the price, reference price, condition grade, variant, brand and picture of a refurbished item. |
| [Refurbed Search API](#refurbed-search-api) | `/v2/refurbed/search` | 100 | Search refurbished products on Refurbed by keyword or search URL |

## Table of contents

- [How it works](#how-it-works)
- [Refurbed Product API](#refurbed-product-api)
- [Refurbed Search API](#refurbed-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=refurbed-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Refurbed Product API

Read one Refurbed product page by URL and get the price, reference price, condition grade, variant, brand and picture of a refurbished item.

`GET | POST https://api.piloterr.com/v2/refurbed/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product URL on www.refurbed.fr or www.refurbed.de, or a path starting with /p/ (read on the French site). |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/refurbed/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.refurbed.fr/p/iphone-17/407277b/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type RefurbedProduct = {
  id?: string;
  url?: string;
  brand?: string;
  color?: string;
  grade?: string;
  image?: string;
  price?: number;
  title?: string;
  storage?: string;
  currency?: string;
  description?: string;
  configuration?: string;
  price_display?: string;
  original_price?: number;
  original_price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.refurbed.fr/p/iphone-17/407277b/",
});

const response = await fetch(`https://api.piloterr.com/v2/refurbed/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as RefurbedProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/refurbed/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.refurbed.fr/p/iphone-17/407277b/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "407277b",
  "url": "https://www.refurbed.fr/p/iphone-17/407277b/",
  "brand": "Apple",
  "color": "Bleu Nébuleux",
  "grade": "Très bien",
  "image": "https://files.refurbed.com/ii/iphone-17-1792155139990838172.jpg",
  "price": 1000,
  "title": "iPhone 17",
  "storage": "256 GB",
  "currency": "EUR",
  "description": "Un smartphone accompagne les échanges, les photos et les petites tâches qui rythment une journée. L’iPhone 17 d’Apple s’adresse à celles …",
  "configuration": "256 GB | Dual-SIM (2 x eSIM) | Bleu Nébuleux",
  "price_display": "1 000,00 €",
  "original_price": 1099,
  "original_price_display": "1 099,00 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Variant code taken from the URL. |
| `url` | string | Product page URL without its query string. |
| `brand` | string | Brand name, or null. |
| `color` | string | Last part of the configuration, or null. |
| `grade` | string | Condition grade, in the language of the site. |
| `image` | string | Product picture URL. |
| `price` | integer | Current price of the shown offer. |
| `title` | string | Product name. |
| `storage` | string | First value in GB or TB of the configuration, or null. |
| `currency` | string | Always EUR. |
| `description` | string | Product text published by the page, or null. |
| `configuration` | string | Selected variant, parts separated by a vertical bar. |
| `price_display` | string | Price text as shown on the page. |
| `original_price` | integer | Reference price for a new item, or null. |
| `original_price_display` | string | Reference price text, or null. |

## Refurbed Search API

Search refurbished products on Refurbed by keyword or search URL: title, image, price in euros, rating, badge and pagination as JSON.

`GET | POST https://api.piloterr.com/v2/refurbed/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a search URL on www.refurbed.fr or www.refurbed.de. A product page URL is rejected. |
| `page` | number | — | Page number, starting at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/refurbed/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "iphone",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type RefurbedSearch = {
  results?: {
    id?: string;
    url?: string;
    badge?: string;
    image?: string;
    price?: number;
    title?: string;
    rating?: number;
    currency?: string;
    price_display?: string;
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
  "query": "iphone",
});

const response = await fetch(`https://api.piloterr.com/v2/refurbed/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as RefurbedSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/refurbed/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "iphone"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "407277b",
      "url": "https://www.refurbed.fr/p/iphone-17/407277b/",
      "badge": "Meilleure vente",
      "image": "https://files.refurbed.com/pi/iphone-17-1787655968.jpg?t=resize&h=300&w=300&t=convert&f=webp",
      "price": 769.99,
      "title": "iPhone 17",
      "rating": 4.8,
      "currency": "EUR",
      "price_display": "769,99 €"
    }
  ],
  "pagination": {
    "next": "https://www.refurbed.fr/search/2/?query=iphone",
    "page": 1,
    "per_page": 16,
    "total_pages": 6,
    "total_results": 91
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings: id, title, url, image, price, price_display, rating, badge and currency. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].badge` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].rating` | number |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the following page, or null). |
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

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Refurbed plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=refurbed-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Refurbed?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/refurbed/product` **100**, `/v2/refurbed/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=refurbed-scraper) for plans.

### What data does the Refurbed API return?

Each endpoint returns structured JSON: **Refurbed Product** — `id`, `url`, `brand`, `color`, `grade`, `image`; **Refurbed Search** — `results[]`, `results[].id`, `results[].url`, `results[].badge`, `results[].image`, `results[].price`.

### How do I paginate Refurbed results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=refurbed-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=refurbed-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=refurbed-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=refurbed-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Refurbed is a trademark of its respective owner. This repository is not affiliated with or endorsed by Refurbed. Examples are released under the MIT license.</sub>
