# SY0-701 CyberCross (Offline-First Edition)

Built to keep playing smoothly even when your internet connection drops or while completely offline.

## Offline & Connection-Drop Guarantees
- **100% Self-Contained Bank & Engine:** All `SY0-701` clues, words, layout generator, keyboard/touch controls, and Why/Why-Not study debriefs live locally inside `index.html`—no external CDNs or live API calls required to play.
- **Offline Service Worker (`sw.js`):** Caches core app files and falls back to `index.html` during navigation disconnects.
- **Automatic Local Progress Save:** Persists your active grid, timer, hints, and difficulty setting in `localStorage` on every move so a sudden disconnect never wipes your puzzle.
- **Live Connection Indicator:** Displays `Online` vs. `Offline (Local)` in the status bar and shows an offline banner if connectivity drops.

## Desktop & Mobile Installation
1. **PWA (Desktop & Mobile):** Host over HTTPS (GitHub Pages, Netlify, Vercel, Cloudflare Pages), open once so the service worker caches assets, then click **Install App** (or **Add to Home Screen** on mobile).
2. **Native Desktop Installers:** Run `npm install` followed by `npm run build:win`, `npm run build:mac`, or `npm run build:linux`.
3. **App Stores:** Wrap the hosted app with **PWABuilder** or **Capacitor** for Google Play (`.aab`) and Apple App Store (`.ipa`).
