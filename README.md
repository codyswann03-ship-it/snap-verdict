# Snap Verdict

Multi-gate bet validation. One play in, bet or pass out.

Installs to your phone's home screen as a real app and works with no signal.

## Put it on GitHub Pages

1. Go to **github.com/new**. Name the repo `snap-verdict`. Set it to **Public** (Pages is free only on public repos). Create it.
2. On the repo page click **Add file → Upload files**.
3. Drag in all six files:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**. Save.
6. Wait about a minute. Your URL is:

   `https://YOUR-USERNAME.github.io/snap-verdict/`

## Install on your phone

**iPhone** — open the URL in **Safari** (not Chrome; only Safari can install to the home screen on iOS). Tap the share button, scroll down, tap **Add to Home Screen**.

**Android** — open in Chrome. Tap the **Install to home screen** button in the app, or use the browser menu → **Install app**.

Once installed it runs full screen with no address bar and works offline.

## Updating it later

Upload the changed file to the repo the same way. The service worker caches aggressively, so bump `CACHE = 'snap-verdict-v1'` to `v2` in `sw.js` whenever you change `index.html`, or the phone will keep serving the old version.

## Notes

- Your log is stored on the device in browser storage. It does not sync between phone and desktop, and clearing site data wipes it.
- Widths default to Pinnacle mainline norms. Switch max width to 30 when checking a prop.
- Enter the exchange's own two-sided line whenever you're betting Novig or ProphetX. It is a hard gate for a reason.
