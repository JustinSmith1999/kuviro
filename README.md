# Kuviro — marketing site

The public site for Kuviro (kuviro.co): a marketing agency for gyms and studios.

Static HTML/CSS/JS. No build step. Hosted on **Netlify**, deployed automatically from this **GitHub** repo — push to `main` and Netlify rebuilds.

## Structure

| File | What it is |
|---|---|
| `index.html` | Home page |
| `how-it-works.html` | The 7-leak methodology deep dive |
| `integrations.html` | The tool stack and what each connection does |
| `case-study.html` | The anonymized 4-location NYC results story |
| `pricing.html` | Audit / Build / Operate + guarantee + FAQ |
| `privacy.html`, `terms.html` | Legal |
| `thanks.html`, `404.html` | Form thank-you + not-found |
| `site.css` | Shared design system used by all marketing pages |
| `favicon.svg` | K monogram |
| `app/` | The client app (login, signup, dashboard, settings) — talks to Supabase |
| `kuviro.js` | First-party visitor tracking snippet |
| `netlify.toml` | Hosting config (publish dir, headers) |

## Deploying

Connected to Netlify via Git. Every push to `main` auto-deploys. To preview locally, open `index.html` in a browser (or run any static server).

## The app & backend

`/app/*` is a static front-end that talks to a Supabase backend (auth, database, Edge Functions). The backend lives in Supabase and deploys separately via the Supabase CLI; this repo only contains the static client.
