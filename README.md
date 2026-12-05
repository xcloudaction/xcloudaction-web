# xcloudaction.com

Static website for [Xcloud Action](https://apps.apple.com/app/xcloud-action/id6467277650). Plain HTML + one CSS file, no build step.

- `index.html` – landing page
- `privacypolicy/index.html` – privacy policy (linked from the App Store, keep the URL `/privacypolicy/`)
- `assets/site.css` – shared styles (light/dark via `prefers-color-scheme`)

Served by GitHub Pages from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `/ (root)`). `.nojekyll` turns off Jekyll.

Preview locally: `python3 -m http.server` and open http://localhost:8000.
