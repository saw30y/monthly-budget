# My Monthly Budget PWA

A mobile-friendly, installable Progressive Web App.

## Features
- Multiple income sources: add/delete
- Fixed expenses: add/delete
- Lifestyle and variable expenses: add/delete
- Multiple EMIs: add/delete
- Automatic totals, balance and EMI-to-income percentage
- Adjustable preferred EMI threshold (default 30%)
- Local device storage and JSON backup import/export
- Service worker for offline use after the first successful visit

## Important: how to install on Android
A PWA must be served from a secure HTTPS website (or localhost for development). Opening `index.html` directly from a file manager does not enable full PWA installation/offline service-worker features.

### Simple hosting choices
1. Upload the contents of this folder to a static HTTPS host such as GitHub Pages, Netlify, or Cloudflare Pages.
2. Open the hosted HTTPS URL in Chrome on Android.
3. Use Chrome menu → **Install app** or **Add to Home screen**.

After the first successful load, the service worker caches the app shell. Your budget entries are stored locally in that browser on that device. Use **Export backup** before clearing browser data or changing phones.

## Files
- `index.html` — app interface and calculator logic
- `manifest.webmanifest` — install metadata
- `sw.js` — offline app-shell cache
- `icon.svg` — app icon
