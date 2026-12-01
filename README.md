# הסל שלנו — Grocery list

A Hebrew (RTL), mobile-first grocery list for two people. Pick items from a closed catalog grouped by category, set the amount (for example תפוח ירוק — 0.5 ק״ג), and check items off in the store.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script in one file. No build step. |
| `catalog.json` | The starter catalog: 8 categories and their items. Loaded on a device's first visit. |

## Features

- Tabs: **רשימה** (the shopping list), **הוספה** (pick from the catalog), **קטלוג** (edit categories and items).
- Amounts with − / + buttons, quick amounts, and units: ק״ג, גרם, יח׳, מארז, ליטר, בקבוק.
- An optional note on each item.
- **אחר** is an open category: type any item that isn't in the catalog.
- Checked items move to "בעגלה" and can be cleared together.
- Light and dark mode.

## Running it

Open `index.html` through any static web server, for example:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000. On an iPhone, open the site in Safari, then Share → Add to Home Screen.

## Current limits

- **No sync yet.** Outside claude.ai the list and catalog are saved in the browser of each device (`localStorage`), so the two phones don't share a list.
- **No photos yet.** Photo upload only works in the claude.ai version, which has its own file storage.

Both need a small backend. The next step is to connect a hosted database (Firebase or Supabase) with sign-in for the two of us. The `Store` object in `index.html` is the only part that talks to storage, so that's the only part that needs to change.

## Data shape

- `catalog`: `{ categories: [{ id, name, open?, items: [{ id, name, unit, photo? }] }] }`
- list items, keyed by catalog item id (or `f_…` for free-text items): `{ itemId, name, cat, catName, qty, unit, note, done, by, at, photo? }`
