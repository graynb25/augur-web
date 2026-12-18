# Augur website

Static landing page for Augur, a DPS meter and boss attack warning overlay
for Aion 2. Plain HTML, CSS and vanilla JavaScript with relative asset
paths, so it can be served from any static host.

## Publishing (owner setup)

1. Push this repository to GitHub.
2. In the repository settings, enable GitHub Pages with source
   "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site then serves at `https://graynb25.github.io/augur-web/`.

The `.nojekyll` file at the root prevents Jekyll processing.

Note: the first public build of Augur (v0.3.0) is not published yet.
This page intentionally links to the release channel in the
augur-releases repository instead of offering a download.
