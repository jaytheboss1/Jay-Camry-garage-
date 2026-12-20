# Jay Camry — My Garage (PWA)

A mobile-first, installable Progressive Web App for a 2023 Toyota Camry LE 2.5L. The app stores owner-entered mileage, service records and reminders in browser localStorage; supports JSON backup/restore; caches the app shell for offline use; and optionally fetches local weather using geolocation and the free Open-Meteo API.

## Deploy free with GitHub Pages
1. Create a free GitHub account if needed and create a new **public** repository (for example `jay-camry-garage`).
2. Upload the *contents* of this folder to the repository root (index.html, styles.css, app.js, manifest.webmanifest, sw.js, README.md and assets/).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear. Open that HTTPS URL in Safari on your iPhone.
6. In Safari tap **Share → Add to Home Screen**. Enable **Open as Web App** if shown, then tap **Add**.

## Notes
- Use HTTPS hosting; service workers and PWA install features require a secure context.
- All garage records remain in that browser's local storage. Export a JSON backup before clearing Safari website data or changing devices.
- Weather requires internet and location permission. It does not work offline.
- The tire specification shown is a manual-listed reference configuration, not a confirmed fitment for this particular car. Verify the driver's-door tire placard and tire sidewall.
- No live OBD-II readings are provided. Diagnostic code lookup is informational only.
