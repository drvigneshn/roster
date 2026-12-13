# Duty Roster Generator — project context

Single-file web app (`index.html`: HTML + CSS + JS inline, no build step).
Libraries load from jsDelivr (exceljs, highs).

- **Live at:** https://roster.pediaos.com
- **Hosting:** GitHub Pages from the `main` branch, root folder.
- **Custom domain:** `CNAME` holds `roster.pediaos.com`; DNS at Hostinger is a CNAME
  `roster` → `drvigneshn.github.io`. Keep `CNAME` and `.nojekyll` in the repo.
- **Deploying:** push to `main`. Always `git fetch` first and never clobber newer work.
- After JS edits, extract the `<script>` block and run `node --check` on it.
- Read `DESIGN.md` before UI changes (tokens, section order, a11y rules).
- Version: header `.credit` shows `vX.Y.Z`; keep it in sync with `CACHE` in `sw.js`.

## PWA / Android
- `manifest.webmanifest`, `sw.js` (offline cache, also caches the jsDelivr solver + exceljs),
  icons `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon-32.png`.
- **Bump `CACHE` in `sw.js` on every change** (`roster-vX.Y.Z`) so installed apps pick up updates.
  `sw.js` only deletes its own `roster-` caches.
- Android = TWA built with PWABuilder from https://roster.pediaos.com. After packaging, put the
  signing SHA-256 in `.well-known/assetlinks.json` (`.nojekyll` makes Pages serve that folder).

## Features worth knowing
- **5b. Fixed slots** (`ST.fixed = [{d:'12', s:['Name1','','Name3']}]`): pins doctors to a date and a
  position; `buildLP`/`buildElastic` force those x=1 (overriding off-days/weekend rule),
  `assignPositions` places them first and fills the rest around them.
