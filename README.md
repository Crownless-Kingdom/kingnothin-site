# KINGNOTHIN teaser

A one-page public teaser for KINGNOTHIN. It is a static site: HTML and CSS only, with self-hosted fonts and no JavaScript.

The page is designed to be published with GitHub Pages from this repository, using GitHub Actions. There is no custom domain in this tree yet.

## Fonts

- **Dosis** is included here under the SIL Open Font License, Version 1.1. The licence file is in `fonts/dosis/OFL.txt`.
- **Panchang** is self-hosted from the official unmodified WOFF2 files. Those files must not be committed to this repository. A GitHub Actions workflow copies them into the Pages artifact from a private store at deploy time. A CI job in the same workflow fails if any `Panchang*` file is tracked.

## Deploy

1. In the organization, create a private repository named `kn-fonts-private`.
2. Put these official, unmodified WOFF2 files in that repository:
   - `fonts/panchang/Panchang-Medium.woff2`
   - `fonts/panchang/Panchang-Semibold.woff2`
3. Create a fine-grained personal access token that can read the contents of `kn-fonts-private` only, and add it to this repository as an Actions secret named `KN_FONTS_TOKEN`.
4. In this repository’s settings, set Pages to deploy with GitHub Actions, and allow the `github-pages` environment if prompted.

Pushes to `main` run the workflow. The workflow does not contain any secret values.
