# Totem website

This repository holds the static site for [totemcomputing.com](https://totemcomputing.com).
The site has no build step and no dependencies.

| File | Purpose |
|------|---------|
| `index.html` | The page |
| `favicon.svg` | The tab icon: the Totem mark on a plate, in light and dark versions |
| `favicon-32.png` | The tab icon for browsers that do not support SVG icons |
| `apple-touch-icon.png` | The home screen icon |
| `CNAME` | The custom domain for GitHub Pages |

## Change the site

1. Edit the files at the repository root.
2. Open `index.html` in a browser and check it in light and dark mode.
3. If an icon changed, increase the number after `?v=` in `index.html`. Browsers keep old icons.
4. Push the change to `main`. GitHub Pages publishes it.
