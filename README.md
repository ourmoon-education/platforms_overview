# Our Moon platform map

A public, high-level map of Our Moon's websites and services: what each is for, who uses it, and how they fit together around the Our Moon Wallet. It is published with GitHub Pages from `main`.

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | The map page: plain HTML, CSS and JavaScript, no build step. Click a card to see more; its connections light up. A link like `index.html#wallet` opens one card directly |
| `sites.json` | Every fact on the map. The page draws everything from this file |
| `platform-map.png` | A picture of the map, offered as a download. Take a new one whenever `sites.json` changes |

> **Temporary (2026-12-05):** at Thomas's request each card also lists staff, admin and console links for his own use. Remove the `links` (and the staff addresses) or take the page down before sharing it more widely.

## Keep it public-safe

This map is public. It stays high-level:

- no secrets, personal data, phone numbers or names of people;
- no internal system names, server or hosting details, or function names;
- no addresses of staff or admin pages: list only addresses the public uses.

## Updating the map

Edit `sites.json`, then open a pull request:

- **A card** (`sites`): `id` (short, unique), `group` (`people`, `wallet`, `partners` or `services`), `name`, `address` (a public address without `https://`, or `null`), `purpose`, `users`, `signin`, `status` (`live` or `waiting`, shown as "Coming soon"), and optionally `status_note`, `parts` and `sub` (an indented card).
- **A connection** (`links`): `from`, `to` (card ids), a short `label`, and `kind`: `people` or `money`. Add `"off": true` for something that is coming soon.
- Change `updated` to the date.

To check it locally, run `python3 -m http.server` in this folder and open http://localhost:8000. Opening `index.html` straight from disk won't load `sites.json` in most browsers.
