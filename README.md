# Gym Notepad

A small, local-first PWA. No dependencies, backend, accounts, or external calls. Enter your own exercise names, one weight per group of three sets, and reps for each set. The last saved session drives the 3 × 10 progression suggestion (all three sets must reach at least ten reps). Your chosen next weight is always manual. Drafts and dated logs are stored in localStorage; export JSON backups regularly.

## Run locally

From this directory: `python3 -m http.server 8000`, then open `http://localhost:8000` in a desktop browser. Localhost permits service workers. A local-network HTTP address on iPhone is not equivalent to localhost and will not support reliable PWA offline installation.

## Install on iPhone

Upload all files in this directory to any static HTTPS host (e.g. a GitHub Pages site or S3 behind CloudFront). Open the URL in Safari, use Share > Add to Home Screen, and launch from the icon. Allow the app to load online at least once; service worker caches the files for offline use. Do not change the hosting origin/path unnecessarily. Export backups from the installed app itself: Safari and the installed app may have separate storage. Clearing site data or removing the app can lose your log.

The included index.html also works as a basic standalone desktop HTML file where browser localStorage permits it, but file:// is not supported for PWA installation.
