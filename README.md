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

v0.3.8 is published on the release channel at
https://github.com/graynb25/augur-releases/releases/tag/v0.3.8 . The page links
directly to the installer, portable zip, SHA-256 checksums and release notes.
Updates are checked in app only when the user enables Update alerts in
Settings; the signed update manifest lives at
https://github.com/graynb25/augur-releases/releases/latest/download/latest.json .

HUD images in `assets/` are alpha-cropped captures from the v0.3.8 release build (`hud-idle.png` 356x157 with the synthetic RAM readout set to the 94 MB measured on that build, `hud-settings.png` 520x314, from augur main 5eeb1c4) with synthetic fixture data only; `hud-combat.png` and `hud-ended.png` 500x382 were re-rendered from the same v0.3.8 build with the v0.3.6 fixtures and layout, changing only the synthetic RAM readout to 109 MB (the Task Manager figure for a live session); `hud-alerts.png` 472x151 has no metrics footer and is carried over from v0.3.6. No live players or personal captures. Refresh them from a new release build when the HUD changes.
