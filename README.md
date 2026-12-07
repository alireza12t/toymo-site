# Toymo landing page

The coming soon page for Toymo, an iPhone app that turns a photo or scan of anything (you, your pet, your favourite thing) into a small 3D printed figure. Designed in Montreal.

Live at https://alireza12t.github.io/toymo-site/

## What's here

- `index.html`: the whole page. Plain HTML, inline CSS and SVG, a few lines of JS. No frameworks, no build step.
- `assets/`: the Lilita One font (self hosted, SIL Open Font License), favicon, iPhone home screen icon, the link preview image (`og.png`), and the app screen graphics (`how-1.webp` to `how-4.webp`, `kit-guide.webp`).
- `privacy.html`: the privacy page (waitlist, plus the services the app uses).
- `terms.html` and `rules.html`: draft Terms of Use and Rules and safety pages, not in effect yet. Every new block is marked Draft.
- `LEGAL-NOTES.md`: what the legal pages cover, how to finish the drafts, and the public sources behind them.
- `COMPETITORS.md`: notes from looking at similar sites, for design ideas only.
- `sitemap.xml`: the pages search engines should index (home and privacy).
- `llms.txt`: a short plain text summary of Toymo for AI tools, with links to the same pages.
- `CREDITS.md`: where the app screen graphics and the demo puppy photo come from, and the font license.

## Search

- The home page head has the title, description, link preview tags and JSON-LD (Organization, WebSite, MobileApplication, FAQPage). Keep the JSON-LD true to the visible page: if the FAQ or the steps change, change it too.
- `terms.html` and `rules.html` carry `noindex` and stay out of `sitemap.xml` and `llms.txt` until they're approved. When they are, remove `noindex` and add them to both.
- A `robots.txt` only works at the host root (https://alireza12t.github.io/robots.txt, in the alireza12t.github.io repo), so there isn't one here. That file needs one line: `Sitemap: https://alireza12t.github.io/toymo-site/sitemap.xml`.
- When the French pages are added, link each English and French page to the other with `hreflang` tags and add the French URLs to `sitemap.xml`.

## Waitlist

The email form posts to a Google Form ("Toymo waitlist") in Alireza's Google account. Each signup lands as a row in the linked Google Sheet "Toymo waitlist (Responses)" in his Drive. The Sheet is private.

The page can't read Google's reply (it's a cross site post), so it checks the email format before sending and shows "You're on the list" once the request goes out.

If the form is ever replaced, update `ACTION` and `FIELD` near the bottom of `index.html` (and the two form `action` and input `name` attributes).

## Deploy

GitHub Pages serves the `main` branch from the repo root. Push to `main` and it's live in a minute or two.
