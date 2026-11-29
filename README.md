# Dynasplint Tracker

A tracker for Dynasplint (elbow brace) usage sessions, built for Dan's own PT routine.

## How it's built

- `index.html` — the whole app
- Installable as a PWA (`manifest.json`, `sw.js`, icons)
- Session data syncs to a Google Sheet via a Google Apps Script web app
- Hosted on GitHub Pages at `https://danspengeman-creator.github.io/dynasplint/`

## Making changes

Edit `index.html` and push to `main` for frontend changes. Changes to data syncing require updating the Apps Script project and then updating the `SCRIPT_URL` constant in `index.html` to match the new deployment.
