# Hero Protocol

A gamified training app: full-body and jump-focused programs, a live workout tracker, XP and ranks, missions, achievements and a dunk tracker. One HTML file, no build step, no server.

## Features

- **Command Center:** today's workout, weekly sessions, streak, hero attributes, nemesis, recent achievements, quick weigh-in and step logging.
- **Elevation program:** full body every training day, built to jump higher and dunk while building a lean, athletic physique. Jump work is on two days, spaced apart; the other days are no-impact. It runs 12-week cycles in three phases and swaps exercises for your equipment and limitations.
- **Workout tracker:** big set controls, last session's numbers, auto rest timer, notes, and saves after every set.
- **Exercise library:** about 80 exercises with instructions, plus a workout builder.
- **Records and stats:** personal records found automatically, plus charts for weekly workouts, volume, muscle groups, body weight and approach vertical.
- **Dunk tracker:** log standing reach and vertical jump, and see how many inches you are from the rim and from dunk height.
- **Progression:** 10 ranks, 59 achievements in 5 rarity tiers, and daily, weekly, monthly and special missions. Every reward pays out once.
- **ATLAS coach:** a built-in coach that answers from your own logged data, with rule-based answers in this version.

## Install on iPhone

1. Open the GitHub Pages link in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. It opens full screen like an app and works offline after the first load.

## Data

Everything is saved in your browser on this device (localStorage). It does not sync between devices, and clearing Safari's website data erases it. Use **Hero › Settings & data › Export my data** to keep a backup.

This GitHub version is separate from the Claude version of the app: progress logged in one does not appear in the other.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | Name, colors and icons for Home Screen install |
| `sw.js` | Offline cache. Bump `CACHE` when you deploy so phones pick up the new version |
| `icon-*.png` | App icons |

## Deploy with GitHub Pages

Settings › Pages › Deploy from a branch › `main` / root. The app is then served at `https://<user>.github.io/hero/`.
