# Custom Order Feasibility Checker
Vanilla HTML/CSS/JavaScript PWA. No runtime libraries, API keys, accounts or external assets. Based on Dimpas_MobileAppDev.pdf, Activities 1–7. The app starts empty; optionally load sample data on Home or Settings (replaces all records after confirmation). Sample stock is already net of the existing confirmed order; tomorrow has 12 free units.

## Run on Windows
Extract the ZIP. Open a terminal in the folder containing index.html. With Python installed, run `python -m http.server 8000` (or `py -m http.server 8000`). Open http://localhost:8000 in Chrome or Edge. Keep the terminal open for the first load. Use the browser's Install app menu if available. Do not use file:// for PWA installation. To stop the server press Ctrl+C.

## Android / APK
1. Publish the contents of this folder to a static HTTPS host (e.g. GitHub Pages). Keep index.html, manifest, service worker, CSS, scripts and icons together. Do not publish personal documents or exported backups.
2. Open the HTTPS URL in Android Chrome, wait for the initial load, then use Install app / Add to Home screen. After initial caching, the app can operate offline.
3. For an APK wrapper, enter the hosted HTTPS URL at https://www.pwabuilder.com/ and follow its Android packaging instructions. A trusted web activity may require Digital Asset Links and signing configuration; follow the generated package instructions. This ZIP is not a compiled APK. Hosting and APK signing have not been performed.

## Workflow
Register materials, create patterns with quantities per item, select a pattern, enter a positive whole quantity and future date, check feasibility, save pending or confirm. Pending orders can be edited, rechecked or cancelled. Confirmation rechecks and commits resources exactly once; confirmed orders cannot be edited or cancelled. Marking completed retains the original capacity commitment. Search and filter orders. Settings changes the global daily limit; each date's remaining capacity is calculated from confirmed/completed orders for that date. No multi-day scheduling. Confirmed orders retain a material snapshot. Referenced materials/patterns cannot be deleted where that would break records. Material quantities are rounded to six decimal places. Customer reference is optional. No login, payments, image analysis, cloud sync or personal data collection beyond optional user-entered references.

## Storage
Single-user localStorage JSON, per browser/origin. Use one active tab; simultaneous multi-tab edits are not supported. Data survives normal reloads but clearing browser data/uninstalling may erase it. Export JSON in Settings for a manual backup; restore UI is not included. A different hosted URL has a separate storage area. Initial internet access is needed for HTTPS installation; subsequent offline use relies on browser cache.

## Testing
Run `node test.js` with Node.js installed. TEST_RESULTS.txt records actual core tests. The document's usability feedback was simulated; no human peer or Android device test is claimed. See browser test results if included. The 2-second target was checked on the development environment, not a reference Android device.

## Files
index.html (entry point), style.css (responsive design), core.js (business rules), app.js (UI and storage), manifest.webmanifest (installation metadata), sw.js (offline caching), icon-192.png and icon-512.png (original generated icons), test.js (automated logic tests), TEST_RESULTS.txt (results). No external runtime dependencies.

## Version 2 — Appearance and compact screens
Replace the existing repository files at the same GitHub Pages URL (especially index.html, app.js, style.css and sw.js). Do not delete the repository or change the URL. The workshop storage key is unchanged; theme preferences use a separate key. Export a backup before updating. Open online and close/reopen the installed app after deployment to allow the updated service worker to activate. No new APK is normally required for this hosted PWA wrapper. Existing offline installations need an online visit to receive the update.

Settings → Themes & Appearance offers original sage, rose, lavender, powder blue, peach, mint and dark mode. Lists and result details scroll independently on normal phone heights; very short screens and long forms can still scroll. Getting started, material preview and backup controls are collapsible.

## Version 2.1
Fresh installations start with no materials, patterns, orders or business name. The default daily capacity is 20 units. Load sample workshop data is always visible on Home and asks for confirmation. Settings > Local data & backup > Clear all workshop data resets records and business settings after confirmation, retaining the selected theme. Existing saved records are not erased on launch. GitHub Pages repositories on the same origin may share browser local storage.

## Version 2.2: Sample mode
Load sample workshop data opens a separate practice workspace. Exit / clear sample data discards that workspace and restores regular records. Theme is shared. Existing records from older versions are treated as regular records, since their origin cannot be reliably identified. To remove old demo records, use Clear all workshop data after backing up.
