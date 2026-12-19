# PANEL — Comic Reader 0.3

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

## Features in 0.3
- Responsive phone/tablet/desktop layout
- Light and dark themes
- Local IndexedDB storage
- WebP/JPG/PNG/AVIF image-sequence import
- CBZ archive import using a locally bundled JSZip library (no CDN required for CBZ)
- Natural numeric sorting for image sequences and CBZ page filenames (001, 002, 010)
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
CBZ support uses the bundled `vendor/jszip.min.js` library and works without a third-party CDN. PDF import still loads PDF.js and its worker from cdnjs, so PDF importing requires an internet connection. The reader itself and CBZ importing can work without that PDF dependency, subject to the browser having loaded the app files and the device retaining its local storage.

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
- `vendor/` — bundled JSZip browser library
- `icons/` — app icons


## Page ordering
For loose image imports and CBZ archives, PANEL sorts filenames naturally and case-insensitively. Use zero-padded names such as `001.webp`, `002.webp`, `010.webp`. If page filenames do not contain sequence numbers or another sortable order, the app cannot reliably infer the intended story order; rename them or arrange them in a CBZ archive first.

## Updating from 0.2
This version intentionally retains the existing IndexedDB database name (`panel-reader-v02`) and schema. Updating the website files at the same GitHub Pages address should leave the comic library stored in that browser profile intact. Still export a full backup from Settings before updating as a precaution.


## Version 0.4 fixes
- Fixed a JavaScript declaration issue that could prevent navigation and imports from initializing on some browsers, especially the installed Android app.
- Updated the service-worker cache version so installed PWAs fetch the corrected app files.
- Refreshed the launcher icon with a full-bleed pink background and no black outer frame.
- Preserved the existing IndexedDB database name (`panel-reader-v02`) so existing local libraries remain available in the same browser profile.
