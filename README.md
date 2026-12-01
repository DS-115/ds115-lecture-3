# DS 115 — Lecture 3: Data Science in the Workplace

Lecture 3 of 6 in **DS 115: Exploring Data Science**.

- **Course home (site):** https://DS-115.github.io/ds115/
- **This site (once published):** https://DS-115.github.io/ds115-lecture-3/

## What's in this repository

- `index.qmd` — landing page for the lecture.
- `slides/day3.qmd` — the lecture slides (Quarto / Reveal.js).
- `theme.scss` and `slides/_metadata.yml` — the shared DS 115 slide theme and deck defaults.

## View it locally

Install [Quarto](https://quarto.org), then from this directory:

```sh
quarto render
```

Open `docs/index.html` in a browser, or use `quarto preview` to watch changes.

## How it's published

The GitHub Actions workflow in `.github/workflows/quarto-github.yml` renders the site on every push to `main` and deploys the output to the `gh-pages` branch. In the repository's GitHub Pages settings, choose **Deploy from a branch** → `gh-pages` → `/`.

## Course navigation

- [DS 115 course home](https://DS-115.github.io/ds115/)
- Previous: [Lecture 2 — From Observations to Answers](https://DS-115.github.io/ds115-lecture-2/)
- Next: [Lecture 4 — Academic Pathways](https://DS-115.github.io/ds115-lecture-4/)
