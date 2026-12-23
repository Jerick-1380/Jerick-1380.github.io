# Instructions for coding agents

This is Jerick Shi's personal site — **pure static HTML/CSS/JS, no framework, no build system**. It was migrated from the al-folio Jekyll theme in July 2026 (the old source lives in git history).

Read `README.md` for the site structure and editing workflows.

Rules:

- All shared styling lives in `assets/css/main.css` (CSS variables at the top define the design system: dark sci-fi, blue/purple/cyan accents; the "v2 upgrade layer" at the bottom holds motion/cursor/research-map styles). All interactivity lives in `assets/js/main.js`. Do not add frameworks or npm dependencies.
- Never put a `transform` on `<body>` (it would become the containing block for every `position: fixed` layer: background canvas, nav, cursor). Page-in/out motion goes on `.hero`, `.page-head`, `main`, `.article`.
- The background is a raw WebGL fragment shader on `#starfield` (`initBackgroundGL` in main.js) with the old 2D starfield as fallback. It renders at 60% resolution and pauses when the tab is hidden. `prefers-reduced-motion` freezes it to one frame and disables the custom cursor, scramble text, grain, and magnetic buttons. Stars are masked so they never sit behind text (`starZones()`): they show in the page gutters and in the hero outside its text column.
- The research map (`[data-research-map]`, full or `="compact"`) is a dependency-free force-directed graph. Its nodes/edges live in `RMAP_DATA` in main.js; add a node + links there when a paper is added. Labels are placed by `placeLabels()`, which picks a free side of each node and hides a label that would overlap another until its node is hovered. Paper cards with `data-node="<id>"` highlight that node on hover.
- Hooks you can put on any element: `data-scramble` (decode-in text on first reveal; optional ms duration), `.reveal` (fade-up on scroll), `.card` (spotlight border + hover), `.card.tilt` (3D tilt), `.btn` (magnetic), `data-depth` inside `.hero` (parallax).
- Nav and footer markup is duplicated across every page. When changing either, update **all** HTML files (`grep -rl 'nav-links' .`).
- Blog posts and project detail pages are generated from markdown in `src/` by `bin/build_articles.py` — edit the markdown and regenerate rather than editing those `index.html` files directly. Listing pages (`blog/index.html`, `projects/index.html`, homepage previews) are maintained by hand.
- Old al-folio URLs are preserved via directory-style paths (`/teaching/`, `/publications/`, `/blog/<year>/<slug>/`) and meta-refresh redirect stubs (`/news/`, `/projects/0_masters_thesis/`, etc.). Don't break these.
- Images: serve a compressed `.webp` at about 2x its display size, with `width`/`height` attributes, and `loading="lazy"` for anything below the fold. Keep readable text at 0.75rem or larger, and put white text on `--grad-btn`, not `--grad` (contrast).
- Deployment: push to `main` → GitHub Actions publishes the repo as-is to `gh-pages`. There is no build step, so whatever is committed must be directly servable. Keep `.nojekyll`.
- `main.css` and `main.js` are linked with a `?v=<timestamp>` cache-buster. **After editing either file, bump the version everywhere** — there is no build step to fingerprint assets, and GitHub Pages serves them with `max-age=600`, so without a bump the change looks like it silently failed in any browser holding the old copy. Use a minute-resolution stamp, not a date: two edits on the same day must not produce the same string. One command: `V=$(date +%Y%m%d%H%M); grep -rl 'main\.css?v=' --include=*.html . | xargs sed -i '' -E "s#(main\.(css|js))\?v=[0-9]+#\1?v=$V#g"` — then do the same in `bin/build_articles.py` and regenerate.
- Verify changes by serving locally (`python3 -m http.server`) and checking the affected pages.
