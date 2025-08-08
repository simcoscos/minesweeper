# Minesweeper PWA (GitHub Pages, scoped)

This build is preconfigured for **https://simcoscos.github.io/minesweeper/**.

- `manifest.webmanifest` → `start_url` and `scope` set to `/minesweeper/`
- `index.html` → service worker registered with `scope: '/minesweeper/'`
- `sw.js` → cache paths prefixed with `/minesweeper/`

## Deploy

1. Create an empty public repo named `minesweeper` under `simcoscos`.
2. Upload all files in this folder to the repo root and commit.
3. In the repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
4. Visit: https://simcoscos.github.io/minesweeper/
