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
pip install scrapy pymongo
```

A local MongoDB server is expected on `mongodb://localhost:27017` (configurable, see below).

## Run

```powershell
cd books
scrapy crawl book
```

Scraped books are written to MongoDB collection `books_db.books`. To also keep a
JSON copy:

```powershell
scrapy crawl book -O books.json
```

## MongoDB storage

Configured in `books/books/settings.py`:

| Setting          | Default                      |
| ---------------- | ---------------------------- |
| `MONGO_URL`      | `mongodb://localhost:27017`  |
| `MONGO_DATABASE` | `books_db`                   |

`books/books/pipelines.py` (`MongoPipeline`, enabled in `ITEM_PIPELINES`) reads
those two settings. Each item is upserted by its `url` field, so re-running the
spider updates existing documents instead of inserting duplicates. A non-unique
index on `url` is created on spider open.

Check what was stored:

```powershell
mongosh
use books_db
db.books.countDocuments()
```

### Cleaning up duplicates from older runs

Earlier versions of the pipeline used `insert_one`, so the collection may
already contain duplicate documents (one per run, per book). To remove them
(keeps one copy of each `url`):

```javascript
use books_db
db.books.aggregate([
  { $group: { _id: "$url", ids: { $push: "$_id" }, count: { $sum: 1 } } },
  { $match: { count: { $gt: 1 } } }
]).forEach(group => db.books.deleteMany({ _id: { $in: group.ids.slice(1) } }))
```

## Changelog

- Fixed `MongoPipeline` reading `MONGO_URI` instead of the `MONGO_URL` setting
  defined in `settings.py` (it previously fell back to a default localhost
  connection by accident). Missing settings now raise a clear error.
- `MongoPipeline.process_item` now upserts by `url` instead of `insert_one`,
  preventing duplicates on repeated crawls; adds a `url` index on spider open
  and a 5 s server selection timeout.
- Fixed `BooksPipeline.process_item` signature (`spider` argument).
- Fixed spacing typo in `items.py` (`scrapy.Field()`).
- Documented MongoDB usage, verification and duplicate cleanup in this README.

## Roadmap

- [x] MongoDB pipeline to store scraped books
