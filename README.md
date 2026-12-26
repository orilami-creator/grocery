# הסל שלנו — Grocery list

A Hebrew (RTL), mobile-first grocery list for two people. Pick items from a closed catalog grouped by category, set the amount (for example תפוח ירוק — 0.5 ק״ג), and check items off in the store.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script in one file. No build step. |
| `firebase-config.js` | The Firebase settings for the shared list (`null` = this phone only). |
| `firestore.rules` | Security rules for Firestore: only your two emails get in. |
| `icon-180.png`, `icon-512.png` | The home screen icon. |
| `.gitlab-ci.yml` | Publishes the site with GitLab Pages (copies the site files into `public/`). |
| `catalog.json` | The starter catalog: the categories and their items. Loaded on a device's first visit; when its `version` goes up, new items are added to phones that already have a catalog. |

## Features

- Tabs: **רשימה** (the shopping list), **הוספה** (pick from the catalog), **קטלוג** (edit categories and items).
- Several lists (סופר, קצב…) that share one catalog: open, rename, close, reopen and delete them in **ניהול רשימות**. Each has its own items and its own התחלתי / סיימתי.
- **נגמר לי**: mark a catalog item (or free text) any time it runs out. Marked items wait at the top of **הוספה** and are unmarked when they go on a list.
- A search bar inside the list that stays in reach while scrolling.
- **נתונים**: recent shopping trips (date, how long, what was bought), top items and categories.
- Amounts with − / + buttons, quick amounts, and units: ק״ג, גרם, יח׳, מארז, ליטר, בקבוק.
- An optional note on each item.
- The same item more than once on a list (שמן זית for cooking and for salads), each with its own amount, note and photo.
- A photo on any item, taken with the camera or picked from the photo library. In the list, a camera next to the name opens it full size; a note icon opens the item's note in a bubble.
- **אחר** is an open category: type any item that isn't in the catalog.
- Checked items move to "בעגלה" and can be cleared together.
- Light and dark mode.

## Running it

Open `index.html` through any static web server, for example:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000. On an iPhone, open the site in Safari, then Share → Add to Home Screen.

## Shared list (Firebase)

When `firebase-config.js` holds a Firebase config, both phones share one list, one catalog and the photos, live. Each of you signs in once with an email and password; the phone stays signed in. While the config is `null`, each phone keeps its own list.

Setup, once:

1. In the [Firebase console](https://console.firebase.google.com), create a project (Google Analytics can be off).
2. **Authentication → Sign-in method**: enable **Email/Password**. Under **Settings → Authorized domains**, add `orilami-creator.github.io`.
3. **Firestore Database → Create database**, in production mode (a nearby location such as `me-west1` Tel Aviv or `eur3`).
4. **Firestore → Rules**: paste `firestore.rules` with your two emails in it, then **Publish**. Only those two accounts can read or write anything.
5. **Project settings → Your apps → Web app**: register an app and copy its `firebaseConfig` into `firebase-config.js`.

The config values are not secret: access is controlled by the rules in step 4.

How it's stored in Firestore: `catalog/main` (the whole catalog), `list/<itemId>` (one document per item on the original list), `lists/<listId>` (`{ name, at, closed?, deleted? }`; the original list is `main` and has no document until renamed or closed), `listItems/<listId>~<itemId>` (items on the other lists, same shape plus `list`), `ranout/<itemId>` (`{ name, cat, catName, by, at }`, what ran out at home, shared by all lists), `people/<uid>` (`{ name }`, shown as "נוסף על ידי…"), `photos/<id>` (`{ data }`, a small JPEG as a data URL), `history/<id>` (`{ type, item, name, qty, unit, by, at, list?, listName?, missing? }`, one per added / changed / bought / unbought / removed / started / finished, for the נתונים tab), `shopping/status` (`{ active, by, startedAt, finishedAt, missing }`, the התחלתי / סיימתי bar of the original list), `shopping/<listId>` (the same for the other lists).

The trips in נתונים are worked out from `history`: what was bought between `started` and `finished` on the same list. Purchases made without pressing התחלתי are grouped by day, with no duration.

התחלתי records the start time (no message). סיימתי opens WhatsApp with a ready message listing what wasn't bought; you tap Send. The number to send to is saved per phone (קטלוג → וואטסאפ); without one, WhatsApp asks which chat.

The first phone to connect starts the shared catalog from its own saved catalog and moves its list into the shared list. When `catalog.json`'s `version` goes up, the shared catalog gets the new items the same way a saved one does.

## Current limits

- Photos are kept small (about 900px) so each fits in one Firestore document.
- Two people editing the catalog at the very same moment: the last save wins.

## Data shape

- `catalog`: `{ version, removed?, categories: [{ id, name, open?, sections?, items: [{ id, name, unit, sec?, since?, photo? }] }] }`
  - `sections` splits a category into headed parts (ירקות has ירקות and פירות); each item's `sec` names its part.
  - To add items for phones that already saved the catalog: raise `version`, and give the new items (or categories) `since: <new version>`. Their own edits and deletions are kept.
  - To take items out on those phones too, list them in the top-level `removed` as `{ id, since: <new version> }`.
  - A category's `nameSince: <new version>` renames it; top-level `orderSince: <new version>` applies the file's category order; `wipeSince: <new version>` clears the shared list, history and shopping status once (catalog, names and photos stay). An item's `nameSince: <v>` renames it and `moveSince: <v>` moves it to the category it's listed under in the file; items already on the list follow (category and name), nothing is removed from the list.
  - Top-level `secVersion`: raise it when a category's `sections` change; phones then use the file's sections, keeping any that still hold items.
- list items, keyed by catalog item id (or `f_…` for free-text items; a second one of the same item is `<item id>__<random>`, and its photo stays with that entry): `{ itemId, name, cat, catName, qty, unit, note, done, by, at, photo? }`
