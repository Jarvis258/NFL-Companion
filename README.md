# NFL Companion 🏈

Clean and complete NFL season companion: weekly schedule and live scores,
division standings and the playoff picture, a playoff bracket that reseeds
by the NFL rulebook, all 32 teams and their stadiums, where to watch,
player and team stat leaders, Monte Carlo playoff and Super Bowl LXI
forecasts, and a plain-English guide to the NFL rulebook — in English,
Spanish, and German.

👉 **[Use NFL Companion now](https://jarvis258.github.io/NFL-Companion/)**

> **Unofficial, fan-made, open-source project**, hosted on GitHub Pages.
> Not affiliated with, endorsed by, or connected to the NFL, any team,
> player, or broadcaster.

## ✨ Features

### 🏆 Season

- 📅 **Full schedule** by week, team, or venue — filters stack, so pick a
  week *and* a team to see just that slice
- 🔴 **Live / Upcoming / All** game views with scores, possession, and
  game-day weather; the page opens on the current week and advances to the
  next week once the previous week's games end
- 📊 **Division standings** and the playoff picture, recomputed from live
  results
- 🪜 **Playoff bracket** that fills in as results arrive and reseeds the
  Divisional round by the NFL rulebook once all three Wild Card games in a
  conference are final; tap a team to advance it manually

### 👕 Teams & venues

- 🧢 **All 32 teams** with current records and full-season schedules
- 🏟️ **Stadiums** with photos, capacity, roof type, and the year each
  venue opened

### 📺 Watching

- 📡 **Broadcast guide** for US and international viewers (Mexico listed
  separately), including Super Bowl LXI broadcast region and language

### 📊 Stats & predictions

- ⭐ **Player and team stat leaders**, refreshed from live data
- 🎲 **Forecast**: Monte Carlo simulation of the rest of the season and
  playoffs, with each team's most likely finish and Super Bowl chances;
  actual playoff results lock in as they happen

### 🌍 Languages

- **English · Español · Deutsch**, switchable any time from the header

### 🎁 Experience

- 📲 **PWA**: installable on Android, iOS ("Add to Home Screen"), and
  desktop Chrome/Edge; works from a baked-in snapshot, then swaps in live
  ESPN data in your browser and refreshes about every minute during games
- 📖 **Rulebook** section explaining NFL rules in plain English
- 🔒 No ads, no sign-in, no tracking

## 📱 Compatibility

- Responsive from small phones to large desktops
- Current Chrome, Edge, Firefox, and Safari (desktop and iOS)

## ⚡ Data

Static site hosted on GitHub Pages, live-updating in the visitor's browser:
the page renders instantly from a baked-in snapshot, then fetches current
scores, standings, and stat leaders from ESPN's public API and swaps them
in, recomputing the playoff picture and forecast. If ESPN can't be
reached, it quietly keeps the snapshot and shows its date.

## 🗂️ Repository layout

```
index.html            the app (must keep this exact name for GitHub Pages)
manifest.webmanifest  PWA manifest
sw.js                 service worker (offline snapshot + install)
icons/                PWA / home-screen icons
assets/
  logos/              32 team logos, e.g. buf.png
  venues/             stadium photos, e.g. 7065.jpg (SoFi Stadium)
```

`index.html` loads images by relative path (`assets/logos/buf.png`,
`assets/venues/7065.jpg`), so `assets/` must sit next to `index.html` at
the repository root, with lowercase folder names. To deploy, upload
`index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` to the repo
root on GitHub Pages — no build step.

## 🙏 Credit

Based on the **[2026 World Cup Open Source Companion](https://github.com/26worldcup/26worldcup.github.io)**
([live site](https://26worldcup.github.io/)) by Tom Chen, used under the
MIT License. The companion concept, layout, and structure are adapted from
that project for the NFL; NFL teams, venues, stats, bracket logic, and
predictions are original to this version. Thank you to the upstream
project for making this possible.

## 📄 License

MIT — see [LICENSE.md](LICENSE.md). Upstream copyright (Tom Chen) is
retained there alongside this project's modifications.
