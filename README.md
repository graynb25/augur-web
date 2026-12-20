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

v0.3.3 is published on the release channel at
https://github.com/graynb25/augur-releases/releases/tag/v0.3.3 . The page links
directly to the installer, portable zip, SHA-256 checksums and release notes.
Updates are checked in app only when the user enables Update alerts in
Settings; the signed update manifest lives at
https://github.com/graynb25/augur-releases/releases/latest/download/latest.json .

HUD images in `assets/` use synthetic fixture data only. `hud-idle.png`
and `hud-settings.png` are alpha-cropped captures from the v0.3.3 release
build (`hud-idle.png` 348x147, `hud-settings.png` 532x244 in the up-to-date
state). `hud-combat.png`, `hud-ended.png` and `hud-alerts.png` are the
unchanged HUD surfaces carried forward from the v0.3.2 release build. Refresh
them from a new release build when the HUD changes.
