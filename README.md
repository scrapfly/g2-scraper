<p align="center">
  <a href="https://scrapfly.io/scrapers/g2"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="G2 Scraper for Python. Software reviews and alternatives." width="100%">
  </picture></a>
</p>

# G2 Scraper for Python

Use `scrape_alternatives` to find competing products. For individual reviews, pass the reviews page URL to `scrape_reviews`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-g2-company-data-and-reviews) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/g2-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [g2.py](g2.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_alternatives` | `product` | `alternatives` |
| `scrape_reviews` | `url` | `max_review_pages` |
| `scrape_search` | `url` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_alternatives '{"product": "PRODUCT"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_alternatives`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "link": {"type": "string"},
      "ranking": {"type": "integer"},
      "numberOfReviews": {"type": "integer"},
      "rate": {"type": "number"},
      "description": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_reviews</code> · author, review</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "author": {
        "type": "object",
        "properties": {
          "authorName": {"type": ["string", "null"]},
          "authorProfile": {"type": ["string", "null"]},
          "authorPosition": {"type": ["string", "null"]}
        }
      },
      "review": {
        "type": "object",
        "properties": {
          "reviewData": {"type": "string"},
          "reviewRate": {"type": ["number", "null"]},
          "reviewTitle": {"type": ["string", "null"]},
          "reviewLikes": {"type": "string"},
          "reviewDilikes": {"type": "string"}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · name, link, image, rate</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "link": {"type": ["string", "null"]},
      "image": {"type": ["string", "null"]},
      "rate": {"type": ["number", "null"]},
      "reviewsNumber": {"type": ["integer", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/g2-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
