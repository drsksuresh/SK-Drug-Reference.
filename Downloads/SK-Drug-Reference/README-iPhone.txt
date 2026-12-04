SK DRUG REFERENCE — IPHONE INSTALLATION

CONTENTS
- index.html: app interface with all formulary entries embedded
- manifest.webmanifest: installable web-app metadata
- sw.js: offline cache service worker
- icon-192.png / icon-512.png: app icons
- SK-Drug-Reference-Offline.html: standalone single-file version (also supplied separately)

IMPORTANT
The standalone HTML contains the entire searchable formulary and can be opened as a local file, but iOS does not reliably offer Add to Home Screen for local files.

For a true Home Screen app with offline caching:
1. Host the contents of this folder on a static HTTPS website (for example, a private HTTPS host).
2. Open that HTTPS address in Safari on the iPhone.
3. Tap Share → Add to Home Screen.
4. Launch the new icon once while online. The service worker caches the app for later offline use.

No medicine data is sent to a server by the app itself; all records are bundled in the app files. If hosted, the web host serves the files on first visit and update visits.
