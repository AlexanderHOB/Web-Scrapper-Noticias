# Web-Scrapper-Noticias

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-4B8BBE)
![Status](https://img.shields.io/badge/status-archived%20(2020)-lightgrey)

A config-driven Python scraper that extracts news articles (title, body, URL) from news site homepages and writes them to CSV.

## What it does

- Takes a news site ID as a command-line argument (the valid choices come from `config.yaml`).
- Downloads that site's homepage and collects article links using a CSS selector.
- Visits each article, extracts its title and body text, and skips articles with an empty body.
- Writes the results to a dated CSV file: `<site>_<YYYY_MM_DD>_articles.csv`.

Each site's URL and CSS selectors live in `config.yaml`, so you can add or adjust a site without changing the code.

## How it works

```
config.yaml ──► HomePage (requests + BeautifulSoup)
                    │  article links (CSS selector)
                    ▼
               ArticlePage per link
                    │  title, body, url
                    ▼
               <site>_<date>_articles.csv
```

- `main.py`: the CLI entry point. It builds absolute URLs from relative links, handles `HTTPError` / `MaxRetryError` per article, and writes the CSV.
- `news_page_objects.py`: Page Object classes. `NewsPage` fetches and parses HTML; `HomePage` exposes `article_links`; `ArticlePage` exposes `title`, `body` and `url`.
- `common.py`: loads `config.yaml` once and caches it.

## Configured sites

| ID | Site | Selectors configured |
|----|------|----------------------|
| `elcomercio` | elcomercio.pe (Peru) | Yes |
| `elcorreo` | diariocorreo.pe (Peru) | Yes |
| `eluniversal` | eluniversal.com.mx (Mexico) | Yes |
| `elpais` | elpais.com (Spain) | Yes |

The `elpais` selectors were checked against the live site in December 2026. The others were written in 2020; those sites' HTML has probably changed since then, so you may need to update their selectors in `config.yaml`.

## Tech stack

- Python 3
- [requests](https://pypi.org/project/requests/): HTTP
- [beautifulsoup4](https://pypi.org/project/beautifulsoup4/): HTML parsing with CSS selectors
- [PyYAML](https://pypi.org/project/PyYAML/): site configuration
- Standard library: `argparse`, `csv`, `logging`, `re`

## Project structure

```
.
├── main.py                 # CLI entry point and scraping flow
├── news_page_objects.py    # HomePage / ArticlePage page objects
├── common.py               # Cached config.yaml loader
├── config.yaml             # Site URLs and CSS selectors
└── *_2020_06_14_articles.csv  # Sample output from a June 2020 run
```

## Getting started

The repo has no requirements file. Install the packages the code imports:

```bash
pip install requests beautifulsoup4 pyyaml
```

Run it from the repository root, because `config.yaml` is loaded from the current directory:

```bash
python main.py elcomercio
```

Replace `elcomercio` with any site ID from `config.yaml`. Run `python main.py --help` to see the choices.

## Adding a site

Add an entry under `news_sites` in `config.yaml`:

```yaml
mysite:
  url: https://example.com/
  queries:
    homepage_article_links: 'article a'
    article_body: '.article-body'
    article_title: 'h1'
```

## Notes

- The CSV columns come from the public attributes of `ArticlePage` (`body`, `title`, `url`). The `eluniversal` sample file has no `url` column, so it was probably produced by an earlier version of the code.
- If no article could be extracted, the run fails when it writes the CSV, because the code reads the column names from the first article.
