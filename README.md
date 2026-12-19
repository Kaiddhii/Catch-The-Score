# Catch The Score

A fast, offline-ready, ball-by-ball cricket scorer built for one thumb at the ground. Runs as a single-page web app with zero backend required.

## Features

- Ball-by-ball scoring with runs, wides, no balls, byes, leg byes, wickets, and undo
- **Retire batter** button right beside **Wicket** for manual *Retired hurt*, *Retired not out*, and *Retired out* (with support for bringing retired batters back)
- Custom match rules: standard all-out, last man bats, penalty wickets, auto-retire run limit, and max overs per bowler
- Live scoreboard, partnership tracking, fall of wickets, and run-by-over bars
- Automatic match history, cross-match player stats, and JSON backup/restore stored locally in the browser
- Progressive Web App (`manifest.webmanifest` + `sw.js`) for offline use and home-screen install

## Files Included

- `index.html` — complete app (HTML, CSS, JS)
- `manifest.webmanifest` — PWA metadata and icons
- `sw.js` — service worker for offline caching
- `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` — app icons
- `.nojekyll` — ensures clean static serving on GitHub Pages

## Deploy with GitHub Pages

1. Create a new repository on GitHub.
2. Upload all files in this folder to the root of the repository (keep the filenames unchanged).
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
5. Open the published URL to use the app or install it to your phone's home screen.
