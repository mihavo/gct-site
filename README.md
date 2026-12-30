# gct-site

The landing page for [gct](https://github.com/mihavo/gct), served at https://gct.mihavo.dev.

## Run it locally

```sh
npm ci
npm start
```

This needs Node 22 or newer and Python 3, and serves the page at http://localhost:8000.

## How it works

`design/landing.dc.html` contains the whole page: markup, styles and behaviour. `build.mjs` turns it into a static site in `dist/`:

- `index.html` is rendered at build time, so the page shows before any JavaScript runs.
- `app.js` makes the page interactive, using Preact.
- Fonts are copied from npm packages, so the page loads nothing from other sites.

| Path | Contains |
| --- | --- |
| `design/landing.dc.html` | The page. Edit this one |
| `public/` | Files copied as they are: dashboard screenshots, favicon, link preview image |
| `build.mjs` | The build script. It also has the page title and description |
| `netlify.toml` | Netlify build command and response headers |

## Deploy

Netlify runs `npm run build` and serves `dist/`.
