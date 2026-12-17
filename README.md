# Books Scraper

A Scrapy spider that scrapes book listings (title, price, URL) from [books.toscrape.com](https://books.toscrape.com/) and follows pagination through the whole catalogue.

## Project layout

```
Scraper/
├── books/               # Scrapy project
│   ├── scrapy.cfg
│   └── books/
│       ├── items.py     # BooksItem: url, title, price
│       ├── pipelines.py
│       ├── settings.py
│       └── spiders/
│           └── book.py  # "book" spider
└── .gitignore
```

The `scraper/` folder is the local Python virtual environment and is not tracked.

## Setup

```powershell
python -m venv scraper
.\scraper\Scripts\Activate.ps1
pip install scrapy
```

## Run

```powershell
cd books
scrapy crawl book -O books.json
```

## Roadmap

- [ ] MongoDB pipeline to store scraped books
