# Cocolo Travel — Catalogue d'activités

A single-page activity catalog for [Cocolo Travel](https://cocolotravel.com), listing bookable experiences in Japan (hiking, food, culture, photography, wellness, adventure, concierge services) with filtering by type, region, duration, difficulty, and season.

Built with [Astro](https://astro.build) content collections and [Alpine.js](https://alpinejs.dev) for client-side filtering/sorting, deployed to Netlify.

## Project structure

```text
/
├── public/
│   ├── admin/              # Decap CMS (git-gateway) config for editing activities via a web UI
│   ├── fonts/               # Roslindale type family
│   └── images/              # Activity photos uploaded via the CMS
├── src/
│   ├── content/
│   │   └── activities/      # One Markdown file per activity (frontmatter + description)
│   ├── content.config.ts    # Zod schema for the `activities` collection
│   ├── pages/
│   │   └── index.astro      # The entire site: hero, filter bar, activity grid, detail modal
│   └── styles/
│       └── global.css
├── astro.config.mjs
└── netlify.toml              # Build command/publish dir, pinned to Node 22
```

## Content model

Each activity is a Markdown file in `src/content/activities/` with frontmatter validated against the schema in [`src/content.config.ts`](src/content.config.ts):

| Field | Type | Notes |
| --- | --- | --- |
| `title` | string | |
| `type` | enum | `hiking`, `cultural`, `food`, `photography`, `wellness`, `adventure`, `service` |
| `region` | enum | `tokyo`, `kyoto`, `osaka`, `hakone`, `koyasan`, `nagoya`, `rural`, `multiple` |
| `duration` | enum | `half-day`, `full-day`, `multi-day` |
| `difficulty` | enum | `easy`, `moderate`, `challenging` |
| `seasons` | enum[] | any of `spring`, `summer`, `autumn`, `winter`; all four renders as a single "Toute l'année" tag |
| `budget` | number (optional) | 1–4, shown as a `$`–`$$$$` scale (part of a global trip price, never an exact figure) |
| `image` | string (optional) | path under `/images`; falls back to a branded placeholder when absent or broken |
| `summary` | string | shown on the activity card |

The Markdown body below the frontmatter is the full description, shown in the detail modal.

Non-technical editors can manage these files through the Decap CMS UI at `/admin` instead of editing Markdown directly — see [`public/admin/config.yml`](public/admin/config.yml).

## Commands

All commands run from the project root:

| Command | Action |
| --- | --- |
| `npm install` | Install dependencies |
| `npm run dev` | Start local dev server at `localhost:4321` |
| `npm run build` | Build the production site to `./dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run astro ...` | Run Astro CLI commands (e.g. `astro check`) |

## Deployment

Deployed via Netlify ([`netlify.toml`](netlify.toml)): `npm run build` publishing `dist/`, pinned to Node 22.
