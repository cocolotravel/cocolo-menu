# Cocolo Travel — Catalogue d'activités

A single-page activity catalog for [Cocolo Travel](https://cocolotravel.com), listing bookable experiences in Japan with filtering by type, city, and duration.

Built with [Astro](https://astro.build) and [Alpine.js](https://alpinejs.dev) for client-side filtering/sorting, deployed to Netlify. The catalogue has no CMS and no local content of its own — **every build fetches the current list of services from Xano** and bakes it into the static page. There is nothing to edit in this repository to change what's on the site; that happens in Xano.

## Project structure

```text
/
├── public/
│   └── fonts/               # Roslindale type family
├── src/
│   ├── pages/
│   │   └── index.astro      # Fetches Xano, maps fields, renders the whole site
│   └── styles/
│       └── global.css
├── astro.config.mjs
├── netlify.toml              # Build command/publish dir, pinned to Node 22, noindex header
├── .env.example               # The two required environment variables (no values)
└── .env                       # Your local values — gitignored, never commit this
```

## Where the content comes from

At the start of every build, [`src/pages/index.astro`](src/pages/index.astro) sends a `GET` request to `XANO_MENU_URL` with an `X-Menu-Key: XANO_MENU_KEY` header, and expects a JSON array of services back. This happens in Node, at build time only — neither the URL nor the key is ever sent to the browser or written into the built output.

The build **fails on purpose** if:

- the request errors or Xano responds with a non-2xx status,
- the response body isn't a JSON array,
- the array is empty,
- or every item in it turns out to be missing an `id`/`title` (so there would be nothing left to publish).

This is deliberate: a broken fetch should never silently ship an empty or stale catalogue.

### Fields read from Xano

Only these fields are read from each item — anything else Xano returns is ignored, so a new column added there can't leak onto the page until someone deliberately wires it up here:

| Xano field | Used for |
| --- | --- |
| `id` | Required. Identity for the shareable link (see below). |
| `title` | Required. Card/modal heading. |
| `quote_text` | Description. Light Markdown (line breaks, `**bold**`, `*italic*`/`_italic_`) rendered to safe HTML — never raw HTML. The card summary is its first one or two sentences. |
| `images` | `images[0]` is the cover photo. Missing, empty, or a photo that fails to load falls back to the branded placeholder. |
| `number_days` | See **Duration** below. |
| `duration` | Minutes. See **Duration** below. |
| `menu_type` | Activity type (`hiking`, `cultural`, `food`, `photography`, `wellness`, `adventure`, `service`, `transport`). Missing type hides the tag and the icon; the type filter simply won't match it. |
| `city` | Powers the **Ville** filter, whose options are only the cities actually present in the current fetch, alphabetically. No city → no tag, excluded by any specific city filter. |
| `menu_budget` | 1–4, shown as the `$`–`$$$$` scale. Anything outside that range is treated as absent. |
| `available_from`, `available_to` | `MM-DD`, yearly (so the range can wrap over New Year). When both are present and valid, rendered as "Du 17 avril au 15 novembre". If only one is set, or either fails to parse, it's treated as having no period at all (not an error — just hidden). |

Every field except `id` and `title` may be empty; the page hides whatever isn't there rather than showing a blank.

### Duration

Computed from `number_days` and `duration` (minutes), not read directly:

1. `number_days` of `0` (or missing) is read as `1`.
2. More than 1 day → **"N jours"**, counted as *Plusieurs jours* in the duration filter.
3. Otherwise, if `duration` is a positive number of minutes → formatted as `"45 min"`, `"2 h"`, or `"2 h 30"`; counted as *Demi-journée* (≤ 300 min) or *Journée complète* (> 300 min).
4. Otherwise → **"1 jour"** (*Journée complète*) — **except** for `transport` and `service` types, which show no duration at all and are excluded from the duration filter.

The "Durée" sort uses the real underlying length (in minutes), not the display bucket.

### Shareable links

Opening a card sets the URL to `#<slugified-title>-<first-8-chars-of-id>`, e.g. `#sumo-show-et-repas-9bfaaac5`. On load, a matching hash re-opens that activity's modal. Matching falls back to just the 8-character id prefix if the human-readable part doesn't match anything (e.g. the title changed in Xano after the link was shared) — the id suffix never changes, so old links keep working. An unknown slug is ignored and the catalogue loads normally.

## Running locally

You need two environment variables, which are **never committed** (`.env` is gitignored):

```bash
cp .env.example .env
# then edit .env:
XANO_MENU_URL="https://…/api:…/services"
XANO_MENU_KEY="the-menu-key"
```

**Quote the values.** `.env` parsing treats an unquoted `#` as the start of a comment and silently truncates everything after it — if the key or URL contains one, wrap the value in double quotes as shown above, or it will be cut short and every request will fail with 403.

`npm run dev` and `npm run build` both load `.env` automatically (via Node's `--env-file-if-exists`, wired into the scripts in `package.json`) — no extra flags needed. On Netlify, the same two names must be set as real environment variables in the site's dashboard (**Site configuration → Environment variables**), not in `netlify.toml` (which is committed and public).

## Commands

All commands run from the project root:

| Command | Action |
| --- | --- |
| `npm install` | Install dependencies |
| `npm run dev` | Start local dev server at `localhost:4321` (fetches Xano on every page load) |
| `npm run build` | Build the production site to `./dist/` (fetches Xano once, fails loudly if it can't) |
| `npm run preview` | Preview the production build locally |
| `npm run astro ...` | Run Astro CLI commands (e.g. `astro check`) |

## Deployment and rebuilds

Deployed via Netlify ([`netlify.toml`](netlify.toml)): `npm run build` publishing `dist/`, pinned to Node 22, with `XANO_MENU_URL`/`XANO_MENU_KEY` set as Netlify environment variables and an `X-Robots-Tag: noindex, nofollow` header on every path.

Because the catalogue is baked in at build time, **a change in Xano does not appear on the live site until the next build runs.** Today that only happens on a push to `main`. If the catalogue needs to reflect Xano changes without a code push, set up a Netlify **Build Hook** (Site configuration → Build & deploy → Build hooks) and either call it from a Xano workflow after a service is published, or schedule it to run periodically — neither is configured yet, since both require Netlify/Xano dashboard access this repo doesn't control.
