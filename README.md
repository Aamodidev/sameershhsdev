# Sameer Shah — Portfolio

A hand-built, single-page portfolio for Sameer Shah, full-stack developer.
No frameworks, no build step: plain HTML, CSS and a small amount of vanilla JS.

## Structure

```
index.html    Page content
styles.css    All styling (custom, no Tailwind/CDN)
script.js     Header state, mobile menu, scroll reveals, age + year
favicon.svg   Monogram favicon
```

## Run it

Open `index.html` directly, or serve the folder:

```powershell
python -m http.server 8080
# http://localhost:8080
```

## Content map

- **Work** (`#work`): Sendkora (sendkora.com), AceNova, Paprio, Foilworth.
  - AceNova: `com.acenova.app`
  - Paprio: `com.paprio.paprio`
  - Foilworth: no verified listing details yet, linked to a Play Store search.
    Update the card once the package name is known.
- **About** (`#about`): bio, facts and toolkit.
- **Contact** (`#contact`): email, WhatsApp, GitHub.

## Notes

- Age is computed in `script.js` from 19 June 2014 (`birthDate`), so it stays correct.
- The copyright year is filled in automatically.
- All motion respects `prefers-reduced-motion`.
- To deploy: any static host works (GitHub Pages, Cloudflare Pages, Vercel, Netlify).
