<p align="center"><img src="icons/icon-512.png" width="160" alt="GRIT flag"></p>

# GRIT: Workout Timer and PR Log

A mid-century styled phone web app with three tabs:

- **Timers**: a countdown or count-up timer, Work / Rest intervals and EMOM, with presets from 5 to 30 minutes.
- **Lifts**: log weight, reps and dates per lift, see your estimated 1RM, a percentage chart and a scrollable progress chart with PR flags. Tap LB / KG to switch units.
- **Settings**: beeps and voice countdown, lifting units, load rounding and bar weight, a text backup of your log, and share or cast.

It is a single static `index.html` with no build step and no dependencies. Fonts load from Google Fonts. All data stays in the browser's localStorage.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Deploy

**Netlify:** New site from Git, pick this repo, leave the build command empty and set the publish directory to `.` (already set in `netlify.toml`).

**GitHub Pages:** Settings > Pages > Deploy from a branch > `main` / root. All paths are relative, so it works under `username.github.io/repo-name/`.

## Install on a phone

Open the deployed URL and choose Add to Home Screen. It installs with the GRIT flag icon and opens full screen.

## Changelog

**1.1** (Dec 31, 2026)
- Work / Rest: Cycles repeat all rounds, with an optional Cycle Rest between them.
- The 3-2-1 flash now plays at the end of every block. Work blocks flash orange so it shows on the green screen.
- Sound: each Start sets up fresh audio and recovers if the phone interrupts it.
- Battery: the running screen redraws only when something moves. While paused or finished it does nothing, and the screen may sleep.
- Timer: an UP / DOWN toggle replaces the ring chart. Presets now run from 5 to 30 min.

**1.0**: First release.
