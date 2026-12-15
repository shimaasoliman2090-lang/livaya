# LIVAYA — Live well. Care daily. (v1 MVP PWA)

Arabic RTL, offline-capable, installable. No build step, no dependencies.

## Run / install on Android
Service workers and install prompts require **HTTPS** (or localhost); opening index.html from a file will not install.
1. Upload this folder's contents to any static HTTPS host (GitHub Pages, Netlify, Cloudflare Pages).
2. Open the URL in **Android Chrome**, wait for first load, then menu ⋮ → **Install app** / **Add to Home screen**.
3. After the first load, core features work offline.
Local test on a computer: `python3 -m http.server 8080` then open http://localhost:8080

## Notifications (read the limits)
- Enable in More → Enable notifications (grant the permission).
- Reminders fire while the app is open or still running in the background. Check runs every 20 s and on return to the app.
- If the app is fully closed or the phone stops it (battery saver), reminders may be late or missing: browsers cannot guarantee local scheduled notifications without a server. Missed ones from the last 15 minutes show when the app reopens.
- Editing the time or deleting an item updates reminders automatically; each item fires once per day/time (no duplicates).
- Notification buttons: Done / Snooze 10 min (snooze works when the app can be reached by the service worker).
- For critical schedules (e.g. supplements from your doctor) also use the phone alarm.

## Backup / restore
More → Export JSON (file livaya-backup-DATE.json). Import validates the file, asks for confirmation, then REPLACES current data.
Data lives in IndexedDB on this device/browser (persist requested). Clearing site data deletes it, so export regularly.
Updating the app keeps data (database version unchanged; later versions will migrate).

## Future APK
Wrap this PWA with PWABuilder.com or Bubblewrap (Trusted Web Activity), or Capacitor (adds reliable native local notifications).

## Tests
`node test.js` — unit tests for scheduling, reminders de-duplication, progress, validation, backup validation.

## Not in v1
Calendar month view, supplements/sleep/exercise screens (can be added as custom items for now), bundled stock photos (add your own photo per item; styled fallbacks shown otherwise), Lucide icons (emoji used).
