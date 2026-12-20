IronLog v5 — expanded training tracker

Update your existing GitHub Pages site:
1. Export a backup from the current app before updating.
2. Unzip this package.
3. In the GitHub repository root, upload and replace index.html and sw.js.
4. Commit the changes to the main branch.
5. Open the site in Safari and refresh. If the old version remains, close the app and reopen it after a short wait for the service worker cache to update.

New features:
- Rest timer with 60/90/120-second presets and automatic 90-second start after marking a set complete.
- Last-workout comparison beside each exercise.
- Personal records and estimated one-rep max.
- Weekly muscle-group set volume estimates.
- Progress photos, compressed and stored locally.
- Weekly training/cardio analytics and 28-day consistency calendar.
- Workout editor, add exercise, and substitute exercise.
- Cardio logging (duration, distance, heart rate, speed, incline).
- Daily calorie and protein totals with editable targets.
- Rolling local backup and full JSON export/import.

Data note: IronLog remains a client-side app. Data is stored in Safari on this iPhone. The rolling backup is also on this device; it is not cloud sync and does not protect against device loss or clearing website data. Export JSON backups regularly and store them somewhere separate. Photos are included in exported backups and may make the file large.

Existing data compatibility: The app keeps the same localStorage key (ironlog-data) and migrates missing fields on load.
