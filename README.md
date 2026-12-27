# StockForge

Inventory for small manufacturers, without the spreadsheet chaos.

Functional MVP for small manufacturers & workshops. Original code (single-file HTML/CSS/JS, localStorage) inspired by the problem space of [InvenTree](https://github.com/inventree/InvenTree) (MIT). No InvenTree code/branding/assets included — see attribution in the page footer/legal section. If forking InvenTree later, comply with its licence.

## Features
- Stock levels with low-stock alerts
- Bin & shelf locations
- SKU search
- CSV export
- Demo sign-in, add/edit/delete/search records, CSV export
- Landing page, pricing ($0/$49/$119/$249), FAQ, privacy, terms, SEO/OG meta, sitemap, robots

## Run locally
Open `index.html` in a browser, or: `python3 -m http.server 8000`

## Deploy (free)
GitHub Pages / Cloudflare Pages / Netlify / Vercel: publish this folder as a static site. No env vars, no backend, no secrets.

## Architecture
Static single-page app; state in browser localStorage (`stockforge_v1`). Next step for production: real auth + Postgres + multi-tenancy + payments.

## Licence
MVP code: MIT (yours to rebrand). Attribution to InvenTree (MIT) retained as above.
