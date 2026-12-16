# Focus OS — Student Command Centre (PWA)

Progressive Web App version of the Focus OS dashboard.

## Features

- **Installable** on desktop and mobile (Chrome, Edge, Safari, Firefox)
- **Offline-capable** via service worker (caches app shell)
- All data still stored in **localStorage** on the device — nothing is sent to a server
- Task manager, focus timer, daily goals, and analytics

## Files

| File | Purpose |
|------|---------|
| `index.html` | Main app (UI + logic) |
| `manifest.json` | Web app manifest (name, icons, display mode) |
| `sw.js` | Service worker for offline caching |
| `icons/` | App icons (72–512px + Apple touch icon) |

## How to run / install

1. Serve the folder over **HTTPS** or **localhost** (required for service workers & install prompts).
   ```bash
   # Example with Python
   cd focus-os-pwa
   python3 -m http.server 8080
   ```
2. Open `http://localhost:8080` in Chrome / Edge / Safari.
3. Use the browser’s **Install** / **Add to Home Screen** option.
4. The app opens in standalone mode (no browser chrome).

## Notes

- Clearing site data will erase tasks and stats (export a JSON backup first).
- Timer accuracy is best when the page stays open; the absolute end timestamp helps when returning from background.
- To update the cached app after changes, bump the `CACHE` name in `sw.js` (e.g. `focus-os-v2`).
