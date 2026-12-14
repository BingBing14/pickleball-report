# Group 1 Pickleball Tournament Report

Tournament Report website for SW2928 Individual and Dual Sports, Group 1, 2FSM-4 (UST).

- Facts: `data/site.json` (event, members, committees), `data/results.json` (scores), `data/gallery.json` (photos, videos, scans)
- Page text: `content/*.html`
- Style: `src/v2/` (gold and black design, described in `DESIGN-v2.md`). The original green design in `src/style.css` / `DESIGN.md` is no longer built.
- Build: `python3 build.py` writes the finished site to `docs/`. Standings and placings are computed from the scores, so change a score only in `data/results.json`.
- Hosting: GitHub Pages, serving the `docs/` folder of the `main` branch.
