# Ledger & Legacy — PWA Setup

This is a fully offline-capable Progressive Web App version of the game.
It saves your progress automatically (using your browser's local storage on
your device) and can be installed to your home screen like a native app.

## Important: PWAs need to be "hosted" somewhere

Browsers only allow installable, offline-capable PWAs to run from **https://**
or **localhost** — not from a file opened directly off your downloads folder.
Pick whichever option below is easiest for you:

### Option A — Free hosting with GitHub Pages (recommended, ~5 minutes)
1. Create a free GitHub account if you don't have one.
2. Create a new repository, e.g. `ledger-legacy`.
3. Upload all files in this folder (`index.html`, `manifest.json`,
   `service-worker.js`, and the `icons/` folder) to the repository root.
4. Go to Settings → Pages → set Source to the `main` branch, root folder.
5. GitHub will give you a URL like `https://yourname.github.io/ledger-legacy/`.
6. Open that URL on your phone in Chrome or Safari.
7. Tap the browser menu → "Add to Home Screen" / "Install app."

### Option B — Netlify Drop (no account needed, ~1 minute)
1. Go to https://app.netlify.com/drop on a computer.
2. Drag this whole folder onto the page.
3. Netlify gives you a live https URL instantly — open it on your phone and
   install it the same way as above.

### Option C — Test locally first (on a computer)
From inside this folder, run:
```
python3 -m http.server 8000
```
Then open `http://localhost:8000` in your browser. Service workers and
installability both work on `localhost`, so this is a good way to confirm
everything works before you deploy it publicly.

## How saving works
Your cash, business levels, and managers are saved to your browser's local
storage every 5 seconds and whenever you close or background the app. That
save lives only on the device/browser you played on — there's no cloud sync,
so installing on a second device starts a fresh ledger there.

## How offline play works
The service worker (`service-worker.js`) caches the game's files the first
time you load it. After that, it will open and run with no internet
connection at all — including calculating what your managers earned while
you were away, the next time you open it.

## Files
- `index.html` — the game itself
- `manifest.json` — tells the browser this is an installable app (name, icons, colors)
- `service-worker.js` — caches files for offline use
- `icons/` — app icons used on your home screen and app switcher
