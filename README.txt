# BRKLIVE19 Football Hosting Package

## Included
- `public/index.html` — landing page
- `public/football-control.html` — match controller
- `public/football-overlay.html` — broadcast overlay
- `firebase.json` — Firebase Hosting configuration
- `.firebaserc` — default Firebase project (`sansai-5730f`)
- `database.rules.json` — example Realtime Database rules for the live data path

## Deploy Hosting
1. Install Node.js if it is not already installed.
2. Open Command Prompt in this extracted folder.
3. Run: `npm install -g firebase-tools`
4. Run: `firebase login`
5. Run: `firebase use sansai-5730f`
6. Run: `firebase deploy --only hosting`

After deployment:
- Controller: `https://YOUR_HOSTING_DOMAIN/football-control.html`
- Overlay: `https://YOUR_HOSTING_DOMAIN/football-overlay.html`

## Realtime Database
Both HTML files point to:
`https://sansai-5730f-default-rtdb.asia-southeast1.firebasedatabase.app/brklive19/football/live.json`

The controller writes match state and the overlay reads it.

## Important security note
`database.rules.json` contains public read/write access ONLY at `/brklive19/football/live` for initial testing. Anyone who knows the database URL can read or change this live match data. Do not use this rule for a public production system. Before public use, implement Firebase Authentication and restrict `.read` and `.write` to authenticated/authorized users. This file is supplied as a reference; it is NOT automatically deployed by `firebase deploy --only hosting`.

If your Firebase project ID shown in Project Settings is not `sansai-5730f`, update `.firebaserc` and the Realtime Database URL in both HTML files before deploying.
