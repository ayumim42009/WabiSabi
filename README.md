# Wabi Sabi website

Plain HTML, CSS and JavaScript. No build step.

## Pages
- `index.html` – home
- `about.html` – what is Wabi Sabi
- `what-we-offer.html`
- `wasabi.html` – varieties and growing regions (placeholder content)
- `farmers.html` – farmer profiles (placeholder content)
- `our-story.html` – mission and team
- `contact.html`

Shared files: `style.css` (colors and fonts are at the top under `:root`), `script.js` (mobile menu, footer year), `images/`.

The menu and footer are repeated in each HTML file. If you add or rename a page, update the `<nav>` in every file.

## Before going live
Search for `PLACEHOLDER` in `wasabi.html` and `farmers.html` and replace with real content.

## Deploy on Cloudflare Pages
1. Push this folder to a GitHub repository (files at the top level).
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Select the repo. Framework preset: None. Build command: empty. Output directory: `/`.
4. Deploy. Every `git push` redeploys automatically.
