# Products Catalog

A simple Node.js project that serves a product catalog using HTML templates and JSON data.

## Features

- Server-side rendering with basic template replacement
- Product overview and product detail pages
- JSON API endpoint for product data

## Routes

- `/` or `/overview` – Product list
- `/product/:slug` – Product detail page
- `/api` – JSON data

## Setup

```bash
npm install
```

## Run

```bash
node index.js
```

Then open `http://127.0.0.1:8000` in your browser.

## Customize

- Update data in `dev-data/data.json`
- Edit templates in `templates/`
