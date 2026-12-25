# augur website

Static landing page for augur, a DPS meter and boss attack warning overlay
for Aion 2. Plain HTML, CSS and vanilla JavaScript with relative asset
paths, so it can be served from any static host.

## Publishing (owner setup)

1. Push this repository to GitHub.
2. In the repository settings, enable GitHub Pages with source
   "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site then serves at `https://graynb25.github.io/augur-web/`.

The `.nojekyll` file at the root prevents Jekyll processing.

v0.3.4 is published on the release channel at
https://github.com/graynb25/augur-releases/releases/tag/v0.3.4 . The page links
directly to the installer, portable zip, SHA-256 checksums and release notes.
Updates are checked in app only when the user enables Update alerts in
Settings; the signed update manifest lives at
https://github.com/graynb25/augur-releases/releases/latest/download/latest.json .

HUD images in `assets/` are alpha-cropped captures from the v0.3.4 release build (built from augur main 8f9ac6d) with synthetic fixture data only: `hud-idle.png` 348x149, `hud-combat.png` 508x359, `hud-alerts.png` 474x181, `hud-ended.png` 508x359, `hud-settings.png` 532x354. No live players or personal captures. Refresh them from a new release build when the HUD changes.
