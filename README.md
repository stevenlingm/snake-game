# Makan Rush

A Singapore-style take on Snake. Drive an MRT train around the city, collect hawker food (each dish adds a carriage), grab the durian before it disappears, and dodge the HDB blocks and barricades that keep going up as you eat.

- Swipe on the board, use the on-screen D-pad, or arrow keys / WASD
- Easy, Normal and Hard, with a best score saved for each
- Sound, vibration and D-pad toggles; pause button (Space on keyboard)
- Installable PWA that works offline

## Project layout

```
index.html             the whole game (HTML, CSS, JS)
manifest.webmanifest   PWA manifest (name, colours, icons)
sw.js                  service worker (offline cache)
vercel.json            Vercel headers for the service worker and manifest
icons/                 app icon (SVG source + PNG sizes, maskable, Apple touch icon)
fonts/                 self-hosted Lexend (SIL Open Font License)
```

No build step and no dependencies: it is a plain static site.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import `stevenlingm/snake-game`.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy. Every push to `main` redeploys automatically.

## Install on a phone

- **Android (Chrome):** open the site and tap **Install** in the game, or use the browser menu → *Install app*.
- **iPhone (Safari):** tap Share → *Add to Home Screen*.

## Releasing an update

Change the files, then bump `VERSION` in `sw.js` (e.g. `makan-rush-v2`) so installed copies pick up the new version.

## Run locally

```
npx serve .
```

Service workers need `http://localhost` or HTTPS, so open the page through a local server rather than as a file.
