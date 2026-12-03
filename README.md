# One Energy North West website

Marketing and lead-generation site for One Energy North West (One Energy Projects Ltd), served at www.c23solar.co.uk. Static — no build step: open `index.html` or serve the folder.

- `index.html` — content
- `styles.css` — design
- `main.js` — pop-up quote form, savings calculator, tabs and section menu
- `manifest.webmanifest`, `sw.js`, `assets/icons/` — make the site installable as an app and usable offline (bump `VERSION` in `sw.js` after changing any file)
- `assets/` — One Energy North West logo (`oenw-mark.svg` leaf; `oenw-logo-light.png` / `oenw-logo-dark.png` lockups rebuilt from the One Energy brand files; replace with the official artwork when available)
- `assets/photos/` — installation photos from the OEP SharePoint folder `OEP-Solar / 10. Branding_OK / Images for Mollie / Domestic`, resized with metadata removed

Before launch:

- Confirm the enquiries address (`data-email` on the quote form in `index.html`). The form currently opens the visitor's email app; swap in a form backend when hosting is chosen.
- Review the draft copy and the calculator assumptions (constants at the top of the calculator block in `main.js`, mirrored in the small print under it).
- Add real accreditations and reviews. No battery or inverter photo was found, so the battery card shows a solar-powered home; swap in a battery photo when one exists.
- Picture rule: only One Energy logos and OEP/OENW installation photos. Never another company's people, projects, text or logos.

The earlier scroll-driven "day of sunlight" design is in the git history.

## Local SEO pages

`tools/build_site.py` generates a page for each area (`solar-panels-<area>/`), `404.html`, `sitemap.xml`, and the structured data and area links in `index.html`. Area wording lives in that script. After editing the header, footer or quote form in `index.html`, or the area text, run:

    python3 tools/build_site.py

## Hosting

The live site is served by GitHub Pages from the `gh-pages` branch at www.c23solar.co.uk (set by the `CNAME` file; DNS is at GoDaddy: four A records for `@` to GitHub's Pages addresses and a `www` CNAME to `solarroboep.github.io`). Copy `CNAME` into every `gh-pages` publish or the custom domain is dropped. After changing any CSS or JS, bump `VERSION` in `sw.js` so installed copies pick up the change.


Facts on the site (1,000+ installs, 15+ years, accreditations, 0% VAT, IWA, finance, customer quotes, contact details) come from the One Energy North West domestic flyer V4 (SharePoint: Marketing › 01. OEP › 10. Leaflets).
