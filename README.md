# joseph-m-ryan.github.io

Joseph M. Ryan's research website, built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages. It started from the [academicpages](https://github.com/academicpages/academicpages.github.io) template; the layouts and styles have since been replaced with a custom design (`assets/css/site.css`, `assets/js/site.js`).

## Editing content

- **Home page** (bio, interests, profile card links, "New preprint" banner): `_pages/about.md`
- **Publications**: one Markdown file per paper in `_publications/` (see below)
- **Projects**: one Markdown file per project in `_portfolio/` (`order:` sets the position on the Projects page)
- **Talks and posters**: one Markdown file per presentation in `_talks/` (see below); they appear in the home page's Recent work carousel alongside papers
- **CV**: generated from `cv/main.tex` (synced from Overleaf) into `_includes/cv-generated.html` and `files/cv.pdf`
- **Site-wide settings** (name, email, profile links): `_config.yml`
- **Nav bar**: `_data/navigation.yml`
- **Images**: `images/`; publication art goes in `images/publications/`

Push to `main` and GitHub Pages rebuilds the site within a minute or two.

## Adding a publication

Create `_publications/YYYY-MM-DD-short-name.md`. Everything lives in the front matter:

```yaml
---
title: "Paper title"
collection: publications
category: preprints            # or manuscripts (journal article); see publication_category in _config.yml
permalink: /publication/YYYY-MM-DD-short-name
date: YYYY-MM-DD               # sets the order and the year heading
authors: "Joseph M. Ryan, Co Author, Another Author"   # your name is bolded automatically
venue: "arXiv:XXXX.XXXXX [quant-ph]"                    # or e.g. "Physical Review Research 8, L022025"
venue_short: "arXiv"           # badge text, e.g. PRR, PRL, arXiv
excerpt: "One sentence for the home-page card and link previews."
abstract: >-
  Shown by the Abstract button and on the paper's own page.
arxiv: "XXXX.XXXXX"            # adds arXiv + PDF buttons
doi: "10.xxxx/xxxxx"           # optional
paperurl: "https://..."        # optional publisher page (Journal button)
pdf: "https://..."             # optional; defaults to the arXiv PDF
highlight: "Featured in ..."   # optional star line; add highlight_url to link it
thumbnail: /images/publications/name-thumb.webp   # 4:3 image for lists and cards
# card_thumbnail: /images/publications/name-card.webp   # optional: a different image for the home card only
# card_thumbnail_style: figure                         # optional: white background, fitted (for plots)
image: /images/publications/name.webp             # full image for the paper page
image_alt: "Describe the image."
projects: [quantum-fptds]      # optional; lists the paper on that project's page
bibtex: |
  @misc{key,
    title = {...},
    ...
  }
---
```

The current publication images are matplotlib schematics drawn by `tools/pub-art/make_art.py`, which
writes both the square image and the 4:3 thumbnail (needs numpy, matplotlib and Pillow):

```bash
python tools/pub-art/make_art.py
```

For other artwork, to make a 4:3 thumbnail from a square image with ImageMagick:

```bash
convert name.webp -crop 1254x940+0+157 +repage -resize 720x540 -quality 82 name-thumb.webp
```

## Adding a talk or poster

Create `_talks/YYYY-MM-DD-short-name.md`. It gets its own page and a card in Recent work, sorted by `date` with the papers:

```yaml
---
title: "Talk or poster title"
collection: talks
type: "Poster"                 # or "Talk"; shown on the badge
date: YYYY-MM-DD               # sets the order in Recent work
event: "Full event name"
event_short: "Les Houches"     # shown on the card
event_dates: "October 26 – November 6, 2026"   # optional; shown on the page instead of the month
location: "City, Country"
event_url: "https://..."       # optional Event button
authors: "Joseph M. Ryan, Co Author"
excerpt: "One sentence for the card."
thumbnail: /images/presentations/name-thumb.webp   # 4:3, 720x540
image: /images/presentations/name.webp             # optional photo on the page
image_alt: "Describe the photo."
image_caption: "Optional caption."
paper: /publication/...        # optional Paper button linking to the related paper
slidesurl: "https://..."       # optional Slides button
---
```

## Local preview (optional)

Requires Ruby + Bundler:

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
