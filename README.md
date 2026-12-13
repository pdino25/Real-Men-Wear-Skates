# Real Men Wear Skates: Title Odds

Playoff and title odds for **Real Men Wear Skates**, an 8-team Yahoo head-to-head points fantasy hockey league, computed with a Monte Carlo simulation of the rest of the season and the playoffs.

**Live site:** https://pdino25.github.io/Real-Men-Wear-Skates/

## What it shows

- **Odds:** title, finals, playoff, regular-season champ and most-points chances for every team, plus projected records and seeds.
- **Next week:** win probabilities for each upcoming matchup.
- **Rosters:** every team's lineup, with injury tags from Yahoo and RotoWire.
- **Update:** paste new results or rosters from Yahoo, add injury adjustments, then download a new `data.js` to commit.

## How the model works

1. Each team's strength is its points per week, shrunk toward the league average to correct for luck (empirical-Bayes shrinkage).
2. Weekly score swing (standard deviation) is measured from the season's scores.
3. The remaining schedule (through week 24) and the playoffs (4 teams, weeks 25–26) are simulated 25,000 times in the browser, with any injury adjustments added for the weeks they cover.
4. Standings use wins, then total points as the tiebreaker.

Everything runs client-side in plain JavaScript; there is no build step and no server.

## Updating the data

1. Open the site's **Update** tab (reload the page first so it has the latest data).
2. Paste a team's Yahoo **Schedule** page, or a finished week's **Matchups** page. Only final scores are read.
3. Click **Download data.js**, then upload it to this repo with **Add file → Upload files** (the file must be named exactly `data.js`) and commit.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page: layout, styles, simulation and update tools |
| `data.js` | League data: settings, schedule and scores, rosters, adjustments |
