# Vibe Factory

Website for **Vibe Factory**, a studio that builds vibe-coded Android apps and Progressive Web Apps.

It's plain HTML, CSS and JS, so there's no build step, and it's hosted on GitHub Pages.

## Highlights
- Black & white design with film grain, a cursor that inverts what it passes over, and a one-click colour flip
- **The Vibe Machine**: visitors type an app idea and watch a build log type itself out while a mock app appears on a phone
- **Shipped work:** PrintMyId (PWA), Activity Tracker (Android), BLOCKFALL (PWA game) and Pocketknife (PWA), with screenshots in `assets/work/`
- The site is itself an installable PWA (manifest + service worker), so it shows the work it sells

## Deploy
1. Merge into `main`.
2. In the repo, go to **Settings → Pages → Source** and choose **GitHub Actions**.
3. The `Deploy to GitHub Pages` workflow publishes the site at `https://<user>.github.io/vibefactory/`.

## SEO
- `robots.txt` and `sitemap.xml` (update `<lastmod>` when content changes)
- Canonical URL, Open Graph / Twitter tags and share image (`assets/og-image.png`, 1200×630)
- JSON-LD structured data in `index.html` for the business and its four apps
- `privacy.html` explains analytics, fonts and the contact form

## Customise
- Contact email: `CONTACT_EMAIL` at the top of `script.js`
- After changing cached files, bump `CACHE` in `sw.js` so visitors get the new version
