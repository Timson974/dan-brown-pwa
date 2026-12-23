Dan Brown: My Collection

A small offline-friendly progressive web app (PWA) for cataloguing my personal collection of Dan Brown novels. It tracks which editions I own (Russian, English, Kazakh), their format and publisher, and my reading progress.

Live app: https://timson974.github.io/dan-brown-pwa/

Features
Catalogue of all 8 Dan Brown novels, from Digital Fortress (1998) to The Secret of Secrets (2025)
For each book: my editions with language, format (hardcover or paperback), publisher, year and ISBN
Reading status (not read, reading, read), a 1 to 5 star rating and personal notes
Search by title, publisher or ISBN
Filters by language (Russian, English, Kazakh) and a "no edition yet" view
Collection summary: books owned, editions and books read
Book covers loaded from Open Library by ISBN, with a fallback icon when no cover is found
Works offline once opened, and can be installed on a phone like a normal app
Export and import of the whole collection as a JSON file for backup
Install on a phone
Open the live app link above in Chrome (Android) or Safari (iPhone).
Android: open the browser menu and choose Install app or Add to Home screen.
iPhone: tap Share, then Add to Home Screen.
Your data

Everything is stored locally in the browser on your device (localStorage). There is no server, no account and no tracking. Use Save a copy (JSON) at the bottom of the page to back up your data, and Load a copy to restore it on another device.

Clearing the browser's site data deletes the collection, so keep a backup.

Tech
Plain HTML, CSS and JavaScript in a single index.html, with no frameworks or build step
Web app manifest and a service worker for installation and offline use
Hosted on GitHub Pages
Project files
File	Purpose
index.html	The app: interface, logic and styles
manifest.json	Install metadata and icons
sw.js	Service worker that caches the app for offline use
icon-192.png, icon-512.png	App icons
Run locally

Service workers need a web server, so opening the file directly will not enable offline mode:

bash
python3 -m http.server 8000

Then open http://localhost:8000.

Roadmap
Links to audiobook editions where available
Photos of covers and shelf
"Wishlist" for editions I want to buy
