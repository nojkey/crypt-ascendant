# Crypt Ascendant

A mobile-first 3D dungeon survivor roguelite. Pick one of eight heroes, survive ten minutes of escalating hordes across three cursed floors (plus an endless mode), ascend your class, and gear up in the Armory.

Everything (game, 3D models, music and sound effects) lives in `index.html`; Three.js loads from a CDN.

## Play / install on your phone
Open the GitHub Pages address for this repository on your phone, then:
- **iPhone (Safari):** Share → **Add to Home Screen**
- **Android (Chrome):** ⋮ menu → **Install app** (or **Add to Home screen**)

It launches full screen from its own icon and works offline after the first visit.

## Files
- `index.html`: the whole game
- `manifest.webmanifest`, `icons/`: home-screen app name and icons
- `sw.js`: offline cache (bump `CACHE` in it to force phones to drop old files)
