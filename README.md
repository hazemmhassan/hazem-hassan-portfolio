# Hazem Hassan, portfolio

The site at https://hazem-hassan-portfolio.pages.dev/: a single-page portfolio built with Vite and React, deployed on Cloudflare Pages.

## Where the content lives

Everything on the page comes from `src/App.jsx`. The copy sits in data arrays at the top of that file, so text edits happen there rather than in the markup:

- `projects`: the project cards, each with challenge, contribution, evidence, current scope, tags, an image and an `href` for its View code link.
- `services` and `problems`: the services and the problems sections.
- `skillGroups`: the technical skills lists.
- `experience` and `education`: the history sections.
- `processSteps`: the five-step process.

## Run it locally

```bash
npm install
npm run dev
```

## Test and build

```bash
npm run test    # Vitest with Testing Library
npm run build   # production build in dist/
```

## Contact form

The form posts to Web3Forms and needs `VITE_WEB3FORMS_ACCESS_KEY`. Set it as an environment variable on the Cloudflare Pages project, and in a local `.env` for development. Without the key the form cannot submit.

## Files

- `src/App.jsx`: the whole page, including the content arrays above.
- `src/App.test.jsx`, `src/setupTests.js`: test setup.
- `src/styles.css`: page styles.
- `public/assets/`: project previews and the portrait.
- `public/Hazem-Hassan-Resume.pdf`: the file the View résumé button opens.
- `index.html` and `public/favicon.svg`.

## Deploy

Cloudflare Pages builds the site from this repository on push to `main`. Vite's standard settings apply: build command `npm run build`, output directory `dist`.
