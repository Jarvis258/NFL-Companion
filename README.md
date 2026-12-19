# NFL Companion

A fan companion for the NFL season: weekly schedule and scores with game-day
weather, division standings and the playoff picture, a tap-to-advance playoff
bracket that reseeds by the NFL rulebook, all 32 teams and their stadiums,
player and team stat leaders, and Monte Carlo predictions for the playoffs
and Super Bowl LXI. Includes a plain-English guide to the NFL rulebook.

## Repository layout

```
index.html      the page (must keep this exact name for GitHub Pages)
assets/
  logos/        32 team logos, e.g. buf.png
  venues/       29 stadium photos, e.g. 7065.jpg (SoFi Stadium)
```

`index.html` loads images by relative path (`assets/logos/buf.png`,
`assets/venues/7065.jpg`), so `assets/` must sit next to `index.html` at the
repository root, with lowercase folder names.

## Credit

Based on the [2026 World Cup Open Source Companion](https://26worldcup.github.io/)
by Tom Chen, used under the MIT License. Layout and structure adapted for the
NFL; NFL teams, venues, stats, and predictions are original to this version.

## Notes

Static site hosted on GitHub Pages. Data is a snapshot — re-export and push to
refresh standings, stats, and predictions. Unofficial fan project, not
affiliated with the NFL.
