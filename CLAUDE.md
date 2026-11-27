# Duty Roster Generator — project context

Single-file web app (`index.html`: HTML + CSS + JS inline, no build step).
Libraries load from jsDelivr (exceljs, highs).

- **Live at:** https://roster.pediaos.com
- **Hosting:** GitHub Pages from the `main` branch, root folder.
- **Custom domain:** `CNAME` holds `roster.pediaos.com`; DNS at Hostinger is a CNAME
  `roster` → `drvigneshn.github.io`. Keep `CNAME` and `.nojekyll` in the repo.
- **Deploying:** push to `main`. Always `git fetch` first and never clobber newer work.
- After JS edits, extract the `<script>` block and run `node --check` on it.
