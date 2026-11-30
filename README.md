# Portfolio

Personal site of Jerónimo Vazza, full stack engineer for data and AI products.

**Live:** https://jeluva.pages.dev

One static page, no build step and no dependencies:

- English by default, with an EN/ES toggle. The Spanish copy lives in a dictionary in the page script. The choice is remembered, and `?lang=es` opens it in Spanish.
- Follows the system theme, dark or light.
- Fonts from Google Fonts (Geist and Geist Mono).

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Hosted on Cloudflare Pages, project `jeluva`:

```
npx wrangler pages deploy . --project-name jeluva --branch main
```
