21-DAY WELLNESS CHALLENGE — iPHONE INSTALLATION

CONTENTS
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT
This is a self-contained static Progressive Web App. It has no account, analytics, or server-side database. Daily entries are stored locally in the browser on the device using localStorage. Export a backup regularly from Progress > Export backup. Do not clear Safari website data unless you have a backup.

TO PUT IT ON YOUR IPHONE
1. Host the contents of this folder at an HTTPS address. A simple option is GitHub Pages:
   a. Sign in to github.com and create a new public repository, e.g. wellness-challenge.
   b. Upload all files in this folder to the repository's root.
   c. In the repository, open Settings > Pages.
   d. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
   e. Wait for GitHub Pages to publish the site. The address will look like https://YOUR-USERNAME.github.io/wellness-challenge/
2. On your iPhone, open that HTTPS address in Safari.
3. Tap the Share button (square with upward arrow).
4. Scroll and tap Add to Home Screen.
5. If offered, enable Open as Web App, then tap Add.
6. Open the new 21-Day Wellness icon from your Home Screen.

NOTES
- The app can work offline after it has been opened online once and its files have been cached.
- Keep using the same Home Screen app/browser context on the same iPhone to access the same local data.
- Browser storage is not a cloud sync or a guaranteed permanent backup.
- Export a JSON backup regularly. Import it on the same or another device to restore entries.
- If you want private hosting, use a private static host or a private Git repository with a hosting provider that supports private deployments. Do not put sensitive health details in a public repository; the repository contains app code, not your entered tracker data.
