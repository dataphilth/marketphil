# marketphil.com

Phil Alexander's candidate/portfolio hub. Sibling to [dataphil.com](https://dataphil.com).

## What this is

A static single-page site showcasing Phil's work. The QR code on Phil's business card points here.

- **Featured project:** dataphil (live at dataphil.onrender.com)
- **More:** MLB Game Center · Wedding Website · Plain Site Prep (WIP)
- **Contact:** email + LinkedIn + dataphil.com

## Stack

Pure static HTML + CSS. No build step, no frameworks, no backend. One `index.html` file — open it in a browser to preview locally.

## Deployment

GitHub Pages. Pushes to `main` auto-deploy.

1. `git push` → GitHub rebuilds Pages (~30s)
2. Live at `dataphilth.github.io/marketphil` (or whatever the Pages URL is)
3. Custom domain `marketphil.com` via CNAME file + DNS record at registrar

## Local preview

Open `index.html` directly in a browser, or serve with any static server:

```
python -m http.server 8080
# then visit http://localhost:8080
```

## Placeholders still to fill in

See `index.html` search for `[` — a few spots need real content:

- MLB Game Center: one-line description + stack + link
- Wedding Website: description + stack + link
- Plain Site Prep: description + status detail
- LinkedIn URL in contact section (currently `#`)
