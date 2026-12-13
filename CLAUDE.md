# closer · Warsaw (m15)

Free map of Warsaw that lights up where a pharmacy, a doctor, green space, a stop etc. are all a short walk from home (personas: you, senior, wheelchair user). Built for the BUILD 4 ALL hackathon. Live: https://bruclikowy.github.io/m15-45c8db72b1/ (GitHub Pages, `.nojekyll`, `robots.txt` blocks indexing).

## This repo is the deploy target, not the source
- `index.html` (~2.7 MB) is a **built, single-file bundle**: Leaflet, GSAP (+ScrollTrigger, SplitText), fonts (base64) and the city data are all inlined. Turf.js loads async from jsDelivr, unpkg as fallback.
- Its parts are named in comments: `app.js` (main logic), `shell.html` (markup + CSS), `portal.js` (computer page / flat list), the i18n script, guide/motion scripts. **Those sources and the browser tests (`build/test_tester.js`) are NOT in this repo.** Edit the sources and rebuild; patch `index.html` directly only if asked, and then keep the source in sync.
- `<script type="application/json" id="builtinData">` = ~1.5 MB of OSM data. Never read or print it whole; search by offset/key.
- `build4all/` = frozen v75 submitted to the jury. **Do not change.**
- `og.png` 1200×630 share image; URLs in `<meta og:*>` are absolute.

## Working with the big file
- Don't `cat` or Read `index.html` whole. Use `grep -n`/`python -I` with byte offsets; find a feature by its `vNN` comment or a `window.__*` handle.
- Data sources: Overpass (live OSM), Nominatim (geocoding, `NOMINATIM_EMAIL` empty), localStorage cache, optional `snapshot.js` (only under `file://`).

## Conventions
- Commits: one per release, message `Publish vNN` (last: v83). Bump NN; no other commit style on `main`.
- Code comments: English, plain words, tagged with version and author, e.g. `/* v81 (Emil): ... */`, `// v66 (Stasiek)`. Comments explain *why*.
- Strict mode IIFEs, no framework, no build-time deps in the page. Test hooks are exposed as `window.__map`, `window.__dvTo`, `window.__showView`, `window.__sheetTo`, `window.__showWelcome`, `window.__dvAll` (old test layout).
- URL flags: `?debug=1`, `?nocache`, `?start`, `?tutorial`, `?lang=pl|en`.
- localStorage keys: `b4a_care_map_prefs`, `b4a_carto_key`, `m15-lang`.
- Theme: `data-theme` light/dark on `<html>`, set before paint from prefs; no choice = system.

## Language (EN source, PL overlay)
- All UI text is written in **English**. Polish comes from the v48 i18n script: a MutationObserver swaps texts via `EX` (exact) and `PAT` (regex) tables; plural helper `pl(n, one, few, many)`; inline `TX('en', 'pl')` in portal code.
- Any new or changed English string needs a Polish entry, or it lands in `window.__i18nMissing` (checked by tests).
- Language choice: `?lang=` > saved choice > browser language. Until 2026-12-14 00:00 CET everyone got English (jury); from then a `pl` browser gets Polish.

## Before publishing
1. Open in a browser over http (not `file://`), check console for errors in EN and `?lang=pl`, light and dark, phone and desktop width.
2. In PL mode `window.__i18nMissing` must be empty.
3. Commit as `Publish vNN`.
