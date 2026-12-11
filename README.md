# Biglots Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This repository shows how to collect public Big Lots data with Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877): the request below points the API’s Universal source at a Big Lots URL, and the API handles proxy selection, rendering and retries before returning the page. There is no dedicated Big Lots endpoint — Universal is the supported route, and the code examples below are ready to run.

- [What is the Big Lots Scraper?](#what-is-the-big-lots-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Big Lots Scraper?

Big Lots is a closeout retailer, and closeout inventory behaves unlike ordinary retail: the
assortment is opportunistic, stock is bought in limited quantities, and a product that is listed
today may simply not exist next month rather than going out of stock and returning.

That makes availability more informative than price here. Stock is store-level, clearance pricing
is marked down in stages rather than set once, and the same category can hold completely different
products week to week. If you are tracking this catalogue, snapshot it often and treat
disappearance as a data point rather than a gap. There is no dedicated Big Lots endpoint, so the
example below uses Web API's Universal source.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877) instead.

## How it works

You can get Biglots results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Biglots page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.biglots.com/c/furniture/office-furniture/_/n-916368633?scm=furniture_jas23_viznav_inspo_office'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/biglots-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!doctype html>\n\t<!--[if (gt IE 9)|!(IE)]><!--><html class=\"no-js\" lang=\"en\"><!--<![endif]-->\n\t<head ... </html>",
      "created_at": "2025-02-20 12:15:54",
      "updated_at": "2025-02-20 12:15:57",
      "page": 1,
      "url": "https://www.biglots.com/c/furniture/office-furniture/_/n-916368633?scm=furniture_jas23_viznav_inspo_office",
      "job_id": "7165680462608747521",
      "status_code": 200
    }
  ]
}
```
With our Biglots Scraper, you can seamlessly harvest public data from any Biglots webpage. You can gather essential product specifics like price, customer testimonials, or descriptions to monitor the market and outshine your competition. If any queries arise, feel free to get in touch with our responsive support team via the live-chat feature or drop us an email at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Clearance tracking | Markdown stages on a product, from first discount to sell-out |
| Assortment turnover | How quickly a category's products are replaced |
| Store-level availability | What is in stock at chosen locations |
| Closeout sourcing research | Which categories and brands appear at closeout pricing |
| Price gap analysis | The same item priced against mainstream retailers |
| Category discovery | Which products surface for a search or department, and how often that set changes |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why do products disappear between scrapes?

That is closeout retail working as intended: limited buys sell through and are not restocked. Record disappearance explicitly rather than treating it as a failed scrape.

### Is stock store-specific?

Largely, yes. Availability is held per store, so a request without a store context gives you the online view rather than a local one.

### Does it render JavaScript?

Yes. Pricing and availability load client-side, so request a rendered page. The example below uses the Universal source.

### Is there a dedicated Big Lots endpoint?

No. Use Web API's Universal source, as the example does, and parse what you need or supply your own parsing instructions.

### Is scraping Big Lots legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877) — the product this example calls, and its Universal source
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877) — retailers with a dedicated endpoint
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=biglots-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
