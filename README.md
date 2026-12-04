# Our Moon platform overview

An interactive map of every Our Moon site and app: what each is for, who uses it, its address, how people sign in, its status, its guide, and how it connects to Core and the other sites.

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | The map page. Plain HTML, CSS and JavaScript: no build step, no dependencies, no external hosts except Google Fonts (Raleway). Click a site to open its panel; its connections light up. A link like `index.html#core` opens one site directly |
| `sites.json` | **Every fact on the map.** The page draws everything from this file |
| `Our Moon Platform Map.png` | The original picture of the map, offered as a download |

Guides are **linked, never copied**, so the overview can't go out of date: vav's guide is at `vav.ourmoon.org/vav-guide`, Core's at `core.ourmoon.org/core-guide`. The old `VAV Compliance Guide.html` was removed on 2026-12-04 because compliance is now built into vav and documented in its own guide.

## Updating the map

Edit `sites.json` only, then open a pull request:

- **A site** (`sites`): `id` (short, unique), `group` (`frappe`, `core`, `appwrite` or `outside`), `name`, `address` (no `https://`), `purpose`, `users`, `signin`, `status` (`live`, `waiting` or `parked`), optional `status_note`, and `guide` (`{"label", "url"}` or `null`). Core also lists its `parts`.
- **A connection** (`links`): `from`, `to` (site ids), a short `label`, and `kind`: `people` (person records), `money` (wallet, mobile money, posting) or `events` (messages). Add `"off": true` for something built but switched off.
- Change `updated` to the date.

Keep it safe to publish: **no secrets, no personal data, no names of role-holders**, and no phone numbers or account details. Facts come from `HANDOFF.md` section 7 and `STATUS.md` in `ourmoon-education/platform-docs`.

To check it locally: `python3 -m http.server` in this folder, then open http://localhost:8000. Opening `index.html` straight from disk won't load `sites.json` in most browsers.

## How it's published

- Today this repository is **public**, and GitHub Pages publishes `main` (root folder). Anything merged to `main` is visible to anyone who has the link.
- Thomas is deciding whether the overview should be **public** or **Our Moon staff only**. The recommendation is staff only, because it describes internal systems. The way to do that, with nothing to build or run:
  1. make this repository private and switch GitHub Pages off (a private repo's Pages site isn't available on a free user account, and the `github.io` address would otherwise stay public);
  2. publish it with **Cloudflare Pages** (connected to this repository, `main`, no build command) at `platform.ourmoon.org`;
  3. put **Cloudflare Access** in front of that address with one rule: emails ending `@ourmoon.org.uk`, signed in with Google or a one-time email code (free for small teams).
- Until he answers, no DNS record is created for it.
