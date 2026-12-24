# Reqo X Website (`reqox-site-pack`)

Zero-dependency static HTML5, CSS3, and ES6 website for **Reqo X**, engineered for direct deployment to GitHub Pages (`https://ganesheigo.github.io/reqox`).

## File Structure

```text
.
├── index.html
├── privacy.html
├── terms.html
├── 404.html
├── site.webmanifest
├── robots.txt
├── sitemap.xml
├── README.md
└── assets/
    ├── css/
    │   ├── tokens.css
    │   └── main.css
    ├── js/
    │   └── app.js
    └── img/
        ├── logo-rx.svg
        ├── favicon.svg
        └── og-preview.svg
```

## 3-Step GitHub Pages Deployment

1. **Create your repository:** Create a public repository named `reqox.github.io` under `https://github.com/reqox`.
2. **Upload the unzipped files:** Unzip `reqox-site-pack.zip` and drag all root files along with the `assets/` folder directly into the repository root, then commit to `main`.
3. **Enable GitHub Pages:** Open **Settings → Pages**, set **Source** to **Deploy from a branch** (`main` / `/ (root)`), and save. Your site will publish at `https://ganesheigo.github.io/reqox/`.

## Quick Customization

If your contact email differs from the default (`hello@reqox.ai`), run a quick find-and-replace across `index.html`, `privacy.html`, and `terms.html` before uploading.
