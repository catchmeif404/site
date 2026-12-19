# catchmeif404.md

Project guidance for any AI coding agent working on the `catchmeif404.com` static site.

Read the parent workspace guidance in `../catchmeif404.md` first. The homepage is the
catchmeif404 product showroom. The anonymous-developer case-file persona is retired (owner decision 2026-11-11); write plain product language.

## Project

- Plain HTML, CSS, and JavaScript. There is no framework or build step.
- `index.html` is a product showroom, not a case file. Each product is a `<section class="rack">`
  with screenshots hanging on a clothes-rail; new products are appended as new rack sections.
  Light theme only (the logo art is on white). Products: figdex (01), Maskman (02), SantaPick (03),
  Seoul Hanger (04), infrawalk (05) and nightshift (06), followed by contact.
  For tool screenshots, use English images in `src` and Korean equivalents in `data-ko`.
  The Products menu switches to a dropdown at 1020px.
- `home.css` owns the homepage tokens, layout, and motion (scroll-driven animations use
  `animation-timeline` with a static fallback; `prefers-reduced-motion` is respected).
  `home.js` owns the EN/KO switch (`site-language` localStorage key) and the
  detail overlay built from each rack's markup (`.hanger-title`, `.hanger-desc`, `.rack-info`,
  `.rack-ctas`; Esc closes, arrow keys step).
- The Shorts Factory privacy policy (`/privacy`, with `privacy.html`, `style.css`, `script.js`) was removed
  2026-11-12: Shorts Factory is not going to production (owner decision). `_redirects` sends
  `/privacy` and `/privacy.html` to `/` (the old page stayed live at `/privacy` until then).
- Visual voice for the homepage: navy `#1B2430` and blue `#2F6BEB` from the 404 logo, Outfit /
  Noto Sans KR / JetBrains Mono. No tagline; the page says what it is (products).
- Assets: `assets/logo-404.png`, `assets/figdex/icon.png`, `assets/figdex/{en,ko}-{orbit,home,solo,me,dex,ranking}.png`,
  and `assets/maskman/icon.png` + `assets/maskman/{title,versus,masks,map,camp,loot}.jpg` (1280x720, captured
  from the game's dev server with headless Chrome).
  `assets/santapick/icon.png` + `assets/santapick/{village,dress,challenge,room,test,home}.jpg` (720x1560, 2x phone captures
  of the local dev server with headless Chrome over CDP; test walkers and a test room, no real users).
  `assets/seoulhanger/icon.png` + `assets/seoulhanger/{map,store-caption,store-page,sales,saved-list,languages}.jpg` (720x1560,
  2x phone captures of the live site with headless Chrome via Playwright, reduced motion so the globe intro is skipped).
  `assets/infrawalk/` shows the fictional store from the bundled demo. `assets/nightshift/` uses the public v0.3.0 ticket replay.
  The figdex screenshots (2026-12-19) use the v0.10.2 Flutter widgets with local demo fixtures. The icon is the release’s play_store_icon_512.png;
  the figure photos in them are free-licence Unsplash photos (ids in `~/development-personal/figdex-store/posters-ko-v2/SOURCES.md`).
- Adding a product: copy a rack section, give it an `id`, update the nav link and the rack index
  number, put screenshots under `assets/<product>/`, and set `data-frame`: `phone` (portrait app shots, `.frame--phone`) or `screen` (16:9 web game shots,
  `.frame--screen`). The detail overlay copies the rack's frame (`#detail-frame` in home.js).
- `figdex/index.html` (`/figdex/`) and `figdex/privacy.html` (`/figdex/privacy`) are standalone, inline-styled, bilingual pages for Google OAuth verification (TK-240). `figdex/privacy.html` is a verbatim copy of figdex `backend/src/main/resources/static/privacy.html` (version 2, effective 2026-11-06; source commit in an HTML comment). Do not edit the policy text here: change it in figdex first, then re-copy.

- `nightshift-jira/privacy.html` (`/nightshift-jira/privacy`) is the bilingual privacy policy of the nightshift for Jira
  Forge app (Codegeist 2026), linked from the app's Atlassian distribution settings. Published 2026-12-07 at the owner's
  request. The app's source is `../nightshift-jira`; change this page when what the app stores changes.

## Development and verification

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` and verify responsive layout at desktop and 375px mobile, EN/KO
selection on the homepage, rack detail open/close/step (Esc, arrow keys), links,
the `/figdex/` pages, and the browser console (no errors). Light
theme only. Do not add a build tool or framework for a small content/layout change.

## Deployment

Cloudflare Pages deploys the main branch through its Git integration. Verify the public URL after each deployment.

## Ads verification

`ads.txt` and the AdSense tag in `index.html` (`ca-pub-6944124131865180`) verify catchmeif404.com
for Google AdSense so subdomain products (SantaPick at `santapick.catchmeif404.com`) can show ads.
No ad units are placed on this showroom page. Added 2026-11-12 at the owner's request.
