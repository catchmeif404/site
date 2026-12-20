# catchmeif404.com

The [catchmeif404 showroom](https://catchmeif404.com) features figdex, Maskman, SantaPick, Seoul Hanger,
[infrawalk](https://catchmeif404.com/#infrawalk) and [nightshift](https://catchmeif404.com/#nightshift). figdex's
OAuth pages live under `/figdex/`.
The homepage can be read in English or Korean with the EN/한국어 switch.

No framework, no build step. Plain HTML/CSS/JS.

## Local development

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Structure

```text
index.html   # product showroom (one <section class="rack"> per product)
home.css     # homepage tokens, layout, motion
home.js      # EN/KO switch, product detail overlay
figdex/      # figdex info + privacy pages (Google OAuth verification)
assets/      # logo, product icons and screenshots
```

To add a product, copy a rack section in `index.html`, give it an `id`, update the nav link and the
rack index number, put screenshots under `assets/<product>/`, and set `data-frame` (`phone` for app shots, `screen` for 16:9 web game shots).
Use `data-ko` for the Korean screenshot when the two locales differ. The developer tool racks use demo data.

The Shorts Factory privacy policy (`/privacy`) was removed on 2026-11-12: Shorts Factory is not
going to production.

## Deploy

Static site, deployed via Cloudflare Pages (git integration — pushing to `main` redeploys, no
build command/output directory needed).

Verified 2026-12-19 on [catchmeif404.com](https://catchmeif404.com/) after Cloudflare Pages deployed
`ad3f042`. All six rails and 34 screenshots loaded at 1280px (EN) and 375px (KO).
The infrawalk and nightshift detail panels responded to keyboard navigation and Escape.

## infrawalk demo

The [read-only demo](https://catchmeif404.com/infrawalk/) serves the fictional store bundled in
infrawalk. In the infrawalk repository, run `npm ci` and `npm run build:demo` from `viewer/`.
Replace this site's `infrawalk/` with that build's `viewer/dist/` and check the three tour steps in both languages.
Never copy a live map or a running server's API response.

[World](https://catchmeif404.com/infrawalk/world/) is included as of infrawalk v0.2.0.
Verified on 2026-12-20 after Cloudflare Pages deployed `1634e39`: the six showroom previews,
queue impact, Map quality and workspace comparison worked on the live site at 1440px (EN)
and 375px (KO). The deployed store JSON matched the fictional demo build.
