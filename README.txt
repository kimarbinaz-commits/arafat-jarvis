ARAFAT JARVIS LIFE MANAGER — starter PWA

WHAT IT DOES
- Offline-first task list, daily dashboard, progress report and local backup.
- Uses browser localStorage, so tasks remain on this device/browser.
- Text-to-speech may work offline if Android has an English speech voice installed.
- Speech-to-text depends on browser/Android support and may require internet.
- Notifications and scheduled checks are best-effort. Android may suspend browser tabs; do not rely on this for critical alarms.
- This is NOT a full local LLM or unrestricted Jarvis-style AI. Its assistant understands a small set of commands and reports on your saved data. A powerful offline LLM on a Galaxy A32 6GB may be slow, memory-constrained, or unsupported.

HOW TO RUN
1. Upload these files to a static HTTPS host (GitHub Pages is one option) or use Replit.
2. Open the hosted index.html in Chrome on Android while online once.
3. In Chrome menu (⋮), choose 'Add to Home screen' or 'Install app' if offered.
4. Open it once, then it should load offline after the service worker has cached it.
5. Go to Settings > Enable notifications. Keep in mind Android can delay notifications if it sleeps the browser.
6. Add tasks or use Settings > Load starter routine. Edit the sample routine to your real schedule.
7. Export backup from Settings regularly.

GITHUB PAGES QUICK PATH
- Create/sign in to GitHub.
- New public repository named arafat-jarvis (or private if your plan supports Pages).
- Upload index.html, manifest.webmanifest and sw.js to repository root.
- Repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
- Wait for the Pages URL, open it on phone, then Add to Home Screen.

PRIVACY
No server/database/API is used by this starter. Data stays in browser storage. If browser data is cleared, data may be lost; export JSON backups.
