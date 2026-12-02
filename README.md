# King Tracker

A personal web app for Stephen King books, with two trackers in one:

- **Reading tracker**: what I've read, 1–5 star ratings, date finished and private comments.
- **Collector tracker**: which books I own, in which formats, plus a wishlist. Quick to check in a bookshop ("Do I have it?").

Live at **https://alvitbabi.github.io/king-tracker/**. It's a PWA, so on iPhone you can add it to the home screen (Share → Add to Home Screen).

## Features

- Cover grid of every book (novels, collections, novellas, non-fiction, Bachman), sortable by release date or A–Z
- Short stories view, grouped by the book they appear in
- Reading / Collection switch: progress bar, filters and card markers follow the mode
- Filters by type, series/universe, length, decade, status and rating
- "What should I read next?" random pick
- Badges, confetti, stats page and CSV export
- Dark horror theme plus light mode

## Data

| What | Where |
| --- | --- |
| Book catalogue (88 books) | `src/data/books.json` |
| Short stories (139) | `src/data/stories.json` |
| Official-site slug mapping | `src/data/sk-works.json` |
| My log (reading + collection) | A Google Sheet, through `apps-script/Code.gs` |

Covers come from the [Open Library covers API](https://openlibrary.org/dev/docs/api/covers) (no key needed). Publication dates are checked against Open Library and Wikipedia.

A monthly GitHub Action (`check-new-releases.yml`) compares the catalogue with stephenking.com and opens an issue when a new book appears.

## Run locally

```bash
npm install
```

```bash
npm run dev
```

To connect to the sheet in development, create `.env.local`:

```
VITE_SHEET_URL=https://script.google.com/macros/s/…/exec
VITE_SHEET_KEY=your-secret-key
```

Other scripts: `npm test` (node:test), `npm run lint` (oxlint), `npm run build`.

## Set up the Google Sheet

One-time steps are in **[SETUP.md](SETUP.md)**: create the sheet, paste the Apps Script, deploy it as a web app, then add `SHEET_URL` and `SHEET_KEY` as GitHub repo secrets.

## Deploy

Every push to `main` runs tests, builds with Vite and publishes to GitHub Pages (`.github/workflows/deploy.yml`).

## Stack

React + Vite, plain CSS, Google Apps Script backend, GitHub Pages hosting.
