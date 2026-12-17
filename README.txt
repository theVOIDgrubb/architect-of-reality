ARCHITECT OF REALITY — DISCOVERY V4

This is the installable web-app edition (PWA). It is not an APK.

FREE PUBLISHING (GitHub Pages):
1. Extract this ZIP. Create a public GitHub repository using a free account.
2. Upload the contents of this ZIP to the root of the repository (not a folder containing them). Include index.html, sw.js, manifest.webmanifest and both icon files; .nojekyll is optional.
3. In Settings > Pages, choose Deploy from a branch, main, /(root), Save.
4. Open the HTTPS address GitHub Pages supplies. Share that address with learners.
5. On Android Chrome choose menu > Install app (or Add to Home screen) when offered. You may also use More > Install app in the game. On iPhone use Safari > Share > Add to Home Screen.
6. Open the app online once to allow caching. Then test in airplane mode. Export progress regularly in More. Each device/browser has its own save.

All educational code and assets are packaged locally; no API, paid server, tracking or account needed to play. Hosting is required for initial install and caching. Clearing browser/site data can erase saves and offline files. No store registration is required. GitHub public repos expose the game source.

For local development, use a local web server (e.g. python -m http.server 8000) from this directory and open http://localhost:8000. A file:// launch cannot register a service worker; use the separate standalone HTML download if you only want offline file playback.

Testing: campaign progression through all 500 answers and mobile-sized browser interactions tested with injected HTML; actual HTTPS hosting, PWA installation and offline service worker behavior on physical Android/iOS were not verified here.
