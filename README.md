# KINGNOTHIN teaser

A one-page public teaser for KINGNOTHIN. It is a static site: HTML and CSS only, with self-hosted fonts and no JavaScript.

The page is designed to be published with GitHub Pages from this repository, using GitHub Actions. There is no custom domain in this tree yet.

## Fonts

- **Xolonium** (display) and **Mina** (body), both under the SIL Open Font License, Version 1.1. See `fonts/LICENSES.md`.
- The fonts are embedded in `fonts/fonts.css` as data URIs, so the page makes no third-party font requests and the deploy needs no private font store or Actions secret.

## Deploy

In this repository's settings, set Pages to deploy with GitHub Actions, and allow the `github-pages` environment if prompted.

Pushes to `main` run the workflow.
