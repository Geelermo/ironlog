# IronLog iPhone workout tracker

This is a no-subscription, browser-based workout tracker designed for iPhone.

## Features
- Five-day training split plus optional biceps and triceps sessions
- Log weight, reps, and completed sets for each exercise
- Record body weight and view a simple trend chart
- Workout history
- Export/import JSON backups
- Local browser storage; no account or subscription

## Important: hosting is required for Home Screen installation
For the full app-like experience (offline caching and Add to Home Screen), publish these files to an HTTPS static host such as GitHub Pages.

### Easiest route: GitHub Pages
1. On iPhone or computer, create/sign in to a GitHub account.
2. Create a new public repository named `ironlog`.
3. Upload all files from this folder to the repository root.
4. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Safari on your iPhone.
6. Tap Share → Add to Home Screen → Add.

You can also host it on another HTTPS static hosting service. The site does not send workout data to a server; entries are saved in Safari's local storage on that iPhone.

## Data warning
Browser data can be lost if Safari website data is cleared or the device is reset. Use Progress → Export backup regularly. Import backup restores it.

## Editing
The routines and app logic are in `index.html`. No build step is required.
