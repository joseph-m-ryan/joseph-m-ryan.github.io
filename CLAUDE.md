# Notes for working on this site

Joseph M. Ryan's research website: https://joseph-m-ryan.github.io (repo `joseph-m-ryan/joseph-m-ryan.github.io`). See `README.md` for how to add publications and projects.

## How it builds and deploys

- GitHub Pages' **classic build** from `main` (no Pages workflow): the `github-pages` gem, i.e. Jekyll 3.10 in `--safe` mode with only whitelisted plugins. No custom plugins and no Jekyll 4 features. Pushing to `main` deploys in about a minute.
- Check a change the way Pages builds it: `JEKYLL_ENV=production bundle exec jekyll build --safe`.
- On the user's Mac the system Ruby (2.6) is too old for the gems. Use the conda env `jekyll` (Ruby 3.3, set up 2026-10-12; gems in `vendor/bundle`): `conda activate jekyll`, and put `$CONDA_PREFIX/bin` first on `PATH` so `bundle` isn't `/usr/bin/bundle`.
- The user pushes straight to `main`; commit or push only when they ask.

## Design and code layout

- Custom design (Oct 2026) modeled on https://functions-lab.github.io (layout, IBM Plex fonts, year-grouped publications, badges, filters) and al-folio sites like https://yuanliu.group/publications/ (thumbnail + Abstract/arXiv/PDF/BibTeX buttons). Light mode is the default (switched from dark on 2026-11-21 via `default_dark_mode` in `_config.yml`); a visitor's toggle choice is remembered in localStorage.
- Styles: `assets/css/site.css` is plain CSS (no Sass) with color tokens on `:root` and `[data-theme="dark"]`. Scripts: `assets/js/site.js` (theme toggle, mobile menu, Abstract/BibTeX panels, copy, publication filters). No jQuery.
- Layouts: `default`, `home` (about.md), `publication`, `project`, `talk`, `single`, `archive`. Publication pieces: `_includes/pub-entry.html`, `pub-links.html`, `pub-meta.html`, `pub-card.html`; talk/poster card: `_includes/talk-card.html`.
- The home page's **Recent work** is a horizontal carousel (`.card-track`, arrows wired in `site.js` via `data-carousel`) of papers and `_talks/` entries merged with `concat` and sorted by date, newest 8. It was a fixed 3-card grid until 2026-12-02; the user switched because more papers and posters kept bumping items off.
- The old academicpages Sass (`_sass/`, `assets/css/main.scss`) and JS (`assets/js/main.min.js`, `_main.js`), plus includes like `sidebar.html` and `author-profile.html`, are still in the repo but no longer used. They're safe to delete.

## Gotchas

- `_layouts/compress.html` collapses whitespace in production, so **inline `<script>` blocks must not use `//` comments** (everything ends up on one line). External JS files are unaffected.
- `base_path` is absolute (`site.url`), so built links point at the production URL. For local preview, `jekyll serve` (development env) overrides the URL; production-mode local builds need a `url:` override config.
- Publication art (square 1254×1254 for the paper page, 4:3 720×540 thumbnail) is drawn with matplotlib by `tools/pub-art/make_art.py`, as toy-model illustrations on the dark theme colors (the user asked for a balance: more artistic than plain plots, with soft glows and no axis frames, but not AI-looking). These replaced AI-generated illustrations on 2026-10-13 because the user was told those looked too AI. On the user's Mac, run it with `/opt/miniconda3/envs/quantum/bin/python` (the base Python has no matplotlib). Run one figure with its key (`escape`, `qfptd`, `crossover`, `parity`) so the others aren't re-rendered. Fonts: Helvetica Neue on the Mac, the Nimbus Sans clone on Linux. The `parity` figure (redone 2026-12-09 at the user's request to include a cat state and a surface trap; a first version with a sideband ladder and bar chart was rejected as too plot-like) shows a surface-electrode trap in perspective with the ion above it, a drive beam whose phase steps follow a 10-segment toy red-sideband parity sequence (fitted offline with scipy, exact matrix elements at η = 0.25, hard-coded so the script needs only numpy, matplotlib and Pillow), and an even cat state's Wigner function labeled ⟨Π⟩ = +1.
- The publication "abstracts" in front matter are short summaries (the newest one was written by Claude), not verbatim arXiv abstracts. The user may swap in the real ones.
- The home page's News and Talks sections (and `_data/news.yml`, `_data/talks.yml`) were removed on 2026-10-12; the full talks list lives only in the CV. Selected talks/posters are now `_talks/` collection docs (added 2026-12-02), shown only in Recent work. The first is the Les Houches 2026 poster: the user chose the school's group photo as its image and did not want the poster PDF online.

## CV pipeline (don't edit `cv/` directly)

Overleaf → private repo `joseph-m-ryan/CV_github` → its `.github/workflows/notify-website.yml` sends a `repository_dispatch` (secret `WEBSITE_DISPATCH_TOKEN`) → this repo's `sync-cv.yml` subtree-pulls into `cv/` (secret `CV_REPO_TOKEN`) → `build-cv.yml` builds `files/cv.pdf` and `_includes/cv-generated.html`.

- `cv/` is a git subtree of `CV_github`; changes to the notify workflow must be made in `CV_github` itself.
- Both secrets hold the same **fine-grained** PAT (`cv-sync`, Contents read/write, scoped to `CV_github` and this repo), rotated from a classic PAT on 2026-08-16. If a classic PAT shows up again, treat it as a regression.
- The pipeline was verified end to end after the account rename (2026-10-08).

## History and open items

- **2026-10-08:** the GitHub account was renamed `joseph-ryan-quantum` → `joseph-m-ryan` (short names like josephryan/jmryan/josephmryan were taken). The old `joseph-ryan-quantum.github.io` now 404s because GitHub doesn't redirect Pages addresses.
- **Open:** bring the old address back as a redirect. The ready-made files and steps are in `tools/old-url-redirect/`; the user has to create the `joseph-ryan-quantum` org first.
- **Open:** update the website link on Google Scholar / ORCID / LinkedIn if they list it.
- **Open:** the user's new preprint (arXiv:2610.09047) isn't in the CV yet; that has to be added in Overleaf.
- **2026-12-09:** added arXiv:2612.08274 ("Robust single-shot parity measurement of a bosonic mode"), the paper behind the Les Houches poster; the poster's `paper:` now links to it and the home "New preprint" banner points to it. **Open:** it isn't in the CV yet (Overleaf).
  It is also the third project, `_portfolio/parity-measurement.md` (Projects card: the matplotlib thumb; project page figure: the Bloch animation below).
  Its home Recent work card shows the user's Bloch-sphere pulse animation instead (`card_thumbnail:` + `card_thumbnail_style: figure`, a card-only override added to `pub-card.html`; the Publications list keeps the matplotlib art). The file is the Noel Lab site's news thumbnail: the GIF from `ParityCleanClean/pulse_design/animations/`, padded to 4:3 and saved as a 720x540 animated WebP (1.4 MB).
- **Open:** the user is adding the poster to the CV in Overleaf (suggested: rename "Selected Talks" to "Talks & Posters").
- **2026-12-04:** the Noel Lab site moved to https://noel-lab-duke.github.io (its own repo, `noel-lab-duke/noel-lab-duke.github.io`); the two lab links in `_pages/about.md` now point there.
- **Search (2026-12-04):** `jekyll-sitemap` makes `/sitemap.xml`. Leftover template pages (tag/category/year/collection/page archives, sitemap, terms) carry `sitemap: false`, and `markdown_generator/` is excluded from the build. Google Search Console is verified by `google235335da40b36b30.html` at the root (keep it byte-for-byte; it's tied to the user's Google account, the same file the Noel Lab site uses). A meta-tag code would go in `google_site_verification:` in `_config.yml`.
