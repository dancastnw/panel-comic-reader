# PANEL — Comic Reader 0.2

A responsive, local-first Progressive Web App (PWA) for WebP/JPG/PNG image sequences, CBZ archives, and PDF comics.

## Launch on Android (recommended)
A PWA must be served from HTTPS (or localhost) to install properly. The easiest path is to publish this folder to a static HTTPS host such as GitHub Pages, Cloudflare Pages, or Netlify. No backend or account system is needed for the app itself.

### GitHub Pages quick route
1. On a computer, sign in to GitHub and create a new public repository named `panel-comic-reader`.
2. Extract this ZIP. Upload the *contents* of this folder (index.html, app.js, styles.css, sw.js, manifest.webmanifest, vendor/, icons/) to the repository root.
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your app URL will look like `https://YOUR-USERNAME.github.io/panel-comic-reader/`.
6. On Android, open that HTTPS URL in Chrome. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen** (wording varies).
7. Launch Panel from the new home-screen icon.

### Android local test (same Wi-Fi)
If you have a computer, you can test without publishing:
1. Extract the folder.
2. Run `python -m http.server 8000` from that folder.
3. Find the computer's local IP address.
4. On Android Chrome, visit `http://COMPUTER-IP:8000`. Some PWA install features require HTTPS; this is mainly for testing.

## Features in 0.2
- Responsive phone/tablet/desktop layout
- Light and dark themes
- Local IndexedDB storage
- WebP/JPG/PNG/AVIF image-sequence import
- CBZ archive import
- PDF import (pages rasterized to WebP for unified reader experience)
- Vertical-scroll and page-by-page modes
- Touch scrolling, keyboard page navigation
- Reading progress and reading history
- In-reader bookmarks
- Rename episodes
- Add episode import entry point
- Full library backup and restore, including comic page data
- PWA manifest and service worker shell caching

## Dependencies and connectivity
The app first looks for local JSZip/PDF.js files under `vendor/`, then falls back to cdnjs if those files are absent. The PDF.js worker is currently loaded from cdnjs. Therefore CBZ/PDF import requires internet access unless you add the vendor libraries and worker yourself. A future hardening pass should bundle and verify all dependencies for fully offline imports.

## Data safety
Comics are stored in the browser's IndexedDB on that device and origin. Browser storage can be cleared by the user or reclaimed by the browser in some circumstances. Use **Settings → Export full backup** regularly. The backup includes comic page data and can be large. Do not clear browser data before exporting a backup.

## Limitations
- This is a functional prototype, not a fully audited production release.
- `Add episode` currently opens the file picker; the current import flow creates a new series rather than attaching the selected file to the existing series. Episode attachment is a next-pass item.
- PDF pages are converted to WebP at import time; very large PDFs can take time and storage.
- Public accounts, cloud sync, public publishing, moderation and creator tools are not included yet.
- No software can be guaranteed issue-free across every browser/device; test with a copy of your comics and keep original files.

## Project files
- `index.html` — application shell
- `styles.css` — responsive interface and themes
- `app.js` — IndexedDB, import, library, reader, bookmarks and backup/restore
- `manifest.webmanifest` — PWA metadata
- `sw.js` — app shell cache
- `vendor/` — JSZip and PDF.js browser libraries
- `icons/` — app icons
