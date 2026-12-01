# הסל שלנו — Grocery list

A Hebrew (RTL), mobile-first grocery list for two people. Pick items from a closed catalog grouped by category, set the amount (for example תפוח ירוק — 0.5 ק״ג), and check items off in the store.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script in one file. No build step. |
| `img/` | Built-in cut-out photos of produce (credits in `img/CREDITS.md`). |
| `catalog.json` | The starter catalog: 8 categories and their items. Loaded on a device's first visit; when its `version` goes up, new items are added to phones that already have a catalog. |

## Features

- Tabs: **רשימה** (the shopping list), **הוספה** (pick from the catalog), **קטלוג** (edit categories and items).
- Amounts with − / + buttons, quick amounts, and units: ק״ג, גרם, יח׳, מארז, ליטר, בקבוק.
- An optional note on each item.
- Built-in photos for produce, with transparent backgrounds. Every phone sees them, because they're part of the site.
- A photo on any item, taken with the camera or picked from the photo library. It replaces the built-in photo on that phone.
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
- **Photos stay on the phone that took them.** Tap the camera next to an item (in קטלוג, or in an item's sheet) to add a photo. Photos are shrunk and saved in the browser (IndexedDB), so they don't reach the other phone yet.

Sharing the list and the photos between phones needs a small backend. The next step is to connect a hosted database (Firebase or Supabase) with sign-in for the two of us. The `Store` object in `index.html` is the only part that talks to storage, so that's the only part that needs to change.

## Data shape

- `catalog`: `{ version, removed?, categories: [{ id, name, open?, sections?, items: [{ id, name, unit, sec?, since?, img?, photo? }] }] }`
  - `img` is a built-in photo path (`img/<id>.webp`); `photo` is one the user added on their phone, and wins when both exist.
  - `sections` splits a category into headed parts (ירקות has ירקות and פירות); each item's `sec` names its part.
  - To add items for phones that already saved the catalog: raise `version`, and give the new items (or categories) `since: <new version>`. Their own edits and deletions are kept.
  - To take items out on those phones too, list them in the top-level `removed` as `{ id, since: <new version> }`.
  - `sections` (ירקות/פירות, חלבי/בשרי/פרווה) currently split ירקות and מקרר.
- list items, keyed by catalog item id (or `f_…` for free-text items): `{ itemId, name, cat, catName, qty, unit, note, done, by, at, photo? }`

## Photo credits

Produce photos: Fruits-360 dataset by Mihai Oltean, CC BY-SA 4.0. Backgrounds removed. See `img/CREDITS.md`.
