# IronLog v6 — muscle maps update

This update improves the exercise muscle diagrams in the active workout screen.

## Update the existing GitHub Pages site from iPhone

1. Download and extract `IronLog_iPhone_Web_App_v6.zip` in the iPhone Files app.
2. Open the existing GitHub repository `Geelermo/ironlog` in Safari.
3. Choose **Add file → Upload files**.
4. Upload only `index.html` and `sw.js` from the extracted folder to the repository root. These replace the existing files with the same names.
5. Commit directly to `main` with message `Update IronLog to v6 muscle maps`.
6. Open the published site in Safari and refresh. If the Home Screen app still shows the old version, close it and reopen after refreshing the Safari site.

The app continues to use the existing `ironlog-data` local browser storage key. Publishing the update does not intentionally clear workout history. Export a JSON backup from Progress before updating as a precaution.

## v6 changes
- Larger front/back muscle illustrations in each exercise card.
- Primary target muscles highlighted lime green.
- Secondary muscles highlighted sage green.
- Updated service worker cache version and network-first HTML loading to reduce stale-page issues.

All workout records remain stored locally in the browser on the device.
