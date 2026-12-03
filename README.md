# site_static/ — deployable site

This folder is what gets published (Netlify today; GitHub Pages at billreno/ncaaw-soccer-elo is being set up).

- `index.html` — entry; `?v=` hashes on `assets/app.js` and `assets/style.css`, plus `window.DATA_V`.
- `assets/` — bundled JS and CSS.
- `data/` — `core.json`, `leaders.json`, `search.json`, `teamseasons.json`, plus `players/` and `schools/` chunks.
- `robots.txt` — currently allows crawling (`Allow: /`). Billy approved Google indexing.
- `_headers` — Netlify cache headers (`max-age=0, must-revalidate` on assets).

Rebuild with `site_src/build_data.py` and `site_src/build_site.sh`. Do not hand-edit hashed assets.
