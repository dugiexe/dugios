# DugiOS

A static web-based portfolio OS built as a single-page experience (`index.html`) with embedded browser games and **Dreamcore FM**, an integrated audio player.

## What's Inside

- `index.html` — Main DugiOS desktop/window interface, launcher, and Dreamcore FM player.
- `ashen-crypt.html` — Action-adventure browser game.
- `flappy.html` — Flappy Bird-style browser game.
- Local MP3 tracks (`505.mp3`, `bargad.mp3`, `catwoman.mp3`, `daft-punk.mp3`, `departure-lane.mp3`, `golden-brown.mp3`) — Wired to Dreamcore FM via HTML5 `Audio`.

## Running Locally

1. Serve the repository root with any local static server (avoid opening `index.html` directly with `file://` if your browser restricts relative assets).
2. Open the local URL in your browser and launch **Games** or **Dreamcore FM**.

## Deployment (GitHub Pages)

1. Keep `index.html`, the game HTML files, and the audio files in the branch root (or update `TRACKS` in `index.html` if you move audio into a `music/` subfolder).
2. In **Settings → Pages**, deploy from **Branch: `main`** and **Folder: `/ (root)`**.
3. Verify case-sensitive filenames after publishing.

## Notes

- Mobile WebViews/iframes can throttle `backdrop-filter` and animations; use external/full-screen launch options for smoother gameplay.
- Portfolio metrics and milestones are static snapshots unless updated manually.
