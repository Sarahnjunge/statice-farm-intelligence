STATICE FARM INTELLIGENCE — GITHUB PAGES PACKAGE

FILES
- index.html: your farm dashboard and records app, with the new brand logo.
- statice-logo.png: full square brand artwork.
- favicon.png: small browser-tab icon.
- icon-192.png and icon-512.png: phone/PWA icons.
- manifest.webmanifest: installable app metadata.
- sw.js: service worker for offline app-shell caching.

PUBLISH TO GITHUB PAGES
1. Extract this ZIP.
2. Open your repository: https://github.com/Sarahnjunge/statice-farm-intelligence
3. Upload ALL files from this folder into the repository root (the same folder as index.html).
4. Commit the changes to your main branch.
5. In Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
6. Open https://sarahnjunge.github.io/statice-farm-intelligence/ while online once so the app shell can be cached.

INSTALL ON A PHONE
- Android: open the site in Chrome, use the browser menu, then choose Install app or Add to Home screen.
- iPhone: open the site in Safari, tap Share, then Add to Home Screen.
- For offline use, open the site online at least once after deployment. Keep your records backed up regularly.

IMPORTANT DATA NOTES
- Farm records use this browser's local storage; photos use IndexedDB on this device/browser.
- GitHub Pages does not sync records between devices.
- Export a full JSON backup regularly. Keep a separate copy somewhere safe.
- The app's advisor uses transparent record-based rules; it does not diagnose plant disease with AI.
- Offline support caches the app files, not live online services.

The original farm records and features in the uploaded HTML have been preserved; only branding and PWA/offline support were added.
