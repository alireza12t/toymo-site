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
- `CREDITS.md`: where the app screen graphics and the demo puppy photo come from, and the font license.

## Waitlist

The email form posts to a Google Form ("Toymo waitlist") in Alireza's Google account. Each signup lands as a row in the linked Google Sheet "Toymo waitlist (Responses)" in his Drive. The Sheet is private.

The page can't read Google's reply (it's a cross site post), so it checks the email format before sending and shows "You're on the list" once the request goes out.

If the form is ever replaced, update `ACTION` and `FIELD` near the bottom of `index.html` (and the two form `action` and input `name` attributes).

## Deploy

GitHub Pages serves the `main` branch from the repo root. Push to `main` and it's live in a minute or two.
