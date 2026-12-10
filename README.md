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

## Editing activities in the browser (`/admin`)

<https://menu.cocolotravel.com/admin/> is a form-based editor (Decap CMS) for the activity files, so staff such as the sales team can update the catalogue without touching code or GitHub. Its fields are defined in [`public/admin/config.yml`](public/admin/config.yml).

**Access** relies on Netlify Identity and Git Gateway, which are configured in the Netlify dashboard, not in this repository. Both must be enabled, and each editor needs to be invited as an Identity user. Logging in and saving have not been tested yet.

The login widget is only loaded on `/admin/`. If an invitation or password-reset email link opens the home page and nothing happens, add `admin/` before the `#` in the address (`https://menu.cocolotravel.com/admin/#invite_token=…`).

**To change an activity:**

1. Log in at `/admin/`.
2. Open **Activités** and pick an activity, or create a new one.
3. Edit the fields. **Budget** sets the `$` to `$$$$` scale; leave it empty to show none. Never enter an exact price in any text field.
4. Publish. This commits straight to `main`, and Netlify redeploys the live site. There is no draft or review step.

Photos uploaded here are stored in `public/images/`.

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
