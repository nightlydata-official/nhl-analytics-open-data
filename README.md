
# NHL Analytics Open Data (Puck Nightly)

Weekly NHL shots with expected goals, team and player xG, goalie GSAx and playoff odds. Updated every week from the live data on [pucknightly.com](https://pucknightly.com/data-license?utm_source=github).

Last update: **2026-12-15** · 49 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/nhl-analytics-open-data/main/data/"
df = pd.read_csv(base + "teams.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/nhl-analytics-open-data", "teams")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/nhl-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/nhl-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/nhl-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786156
- Live JSON API: https://pucknightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### teams
Team season metrics: record, expected goals for and against (all situations and 5-on-5), slot shots, finishing and goaltending against expected.

- `data/teams.csv` (32 rows, 23 columns)

Live JSON: https://pucknightly.com/api/open?part=teams

### skaters
Skater season stats with individual expected goals (ixG) and goals above expected.

- `data/skaters.csv` (826 rows, 18 columns)

Live JSON: https://pucknightly.com/api/open?part=skaters

### goalies
Goalie season stats with goals saved above expected (GSAx), calibrated to league scoring.

- `data/goalies.csv` (81 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=goalies

### games
Every finished game this season: score, ending, shots and expected goals for both teams.

- `data/games.csv` (535 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=games

### shots
Every unblocked shot this season: coordinates (attacking right, net at x=89), shot type, strength, empty net, goal and the Puck Nightly expected-goals value.

- `data/shots.csv` (44551 rows, 16 columns)

Live JSON: https://pucknightly.com/api/open?part=shots

### playoff-odds
Playoff odds from 10,000 season simulations: projected points, 10th-90th percentile, playoff, division and Presidents' Trophy odds.

- `data/playoff-odds.csv` (32 rows, 11 columns)

Live JSON: https://pucknightly.com/api/open?part=playoff-odds

### milestones
Career milestones players are closest to, with the season pace and games to go.

- `data/milestones.csv` (273 rows, 9 columns)

Live JSON: https://pucknightly.com/api/open?part=milestones

### xg-model
The expected-goals model: logistic regression coefficients and test metrics.

- `data/xg-model-metrics-temporal-calibration.csv` (11 rows, 5 columns)
- `data/xg-model-metrics-calibration.csv` (11 rows, 5 columns)

Live JSON: https://pucknightly.com/api/open?part=xg-model

### goalie-wall
Goalie Wall: every goalie's shots on goal, goals, save percentage, league save percentage from the same zone and goals saved above expected in nine shot-origin zones (depth: tight <=20 ft, mid 20-40 ft, long >40 ft; lane from the shooter's view L/C/R, mapped to the goalie's glove or blocker side from his catching hand), this season and the last two seasons. Shot origin only: the NHL feed has no net-entry location. Empty-net and shootout excluded.

- `data/goalie-wall.csv` (1683 rows, 21 columns)

Live JSON: https://pucknightly.com/api/open?part=goalie-wall

### players
Player directory: one row per player the site tracks (current and recent NHL players), with player_id (the key used in every other table), name, position, shooting/catching hand, number, current team, birth date and country, height and weight. Plain facts, no photos.

- `data/players.csv` (1155 rows, 14 columns)

Live JSON: https://pucknightly.com/api/open?part=players

### schedule
Full schedule of this season: one row per regular-season or playoff game, played or not, with date, UTC start, venue, neutral-site flag, status, final score when played and each team's rest days and back-to-back flag coming into the game.

- `data/schedule.csv` (1344 rows, 16 columns)

Live JSON: https://pucknightly.com/api/open?part=schedule

### team-games
Team game log: one row per team per finished game this season (regular season and playoffs) with result, goals, shots, shot attempts, expected goals for and against (all situations and 5-on-5), power-play goals and xG, hits, faceoffs, giveaways, takeaways, penalties and rest days.

- `data/team-games.csv` (1070 rows, 40 columns)

Live JSON: https://pucknightly.com/api/open?part=team-games

### skater-games
Skater game log: one row per skater per finished game this season (regular season and playoffs) with goals, assists, shots, individual expected goals (ixG) and unblocked attempts, time on ice, shifts, hits, blocks, giveaways, takeaways, penalty minutes and faceoff percentage.

- `data/skater-games.csv` (19260 rows, 25 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-games

### goalie-games
Goalie game log: one row per goalie appearance this season (regular season and playoffs) with start flag, decision, time on ice, shots against, saves, goals against, expected goals against (calibrated to league scoring) and goals saved above expected for that game.

- `data/goalie-games.csv` (1130 rows, 18 columns)

Live JSON: https://pucknightly.com/api/open?part=goalie-games

### team-strength-splits
Team results by strength state this regular season: one row per team per state (5v5, 4v4, 3v3, power play, penalty kill, extra attacker, facing an extra attacker) with approximate minutes, shot attempts, shots, goals and expected goals for and against, and xG per 60 minutes.

- `data/team-strength-splits.csv` (224 rows, 14 columns)

Live JSON: https://pucknightly.com/api/open?part=team-strength-splits

### team-score-states
Score effects: one row per team per score state (trailing by 2+, trailing by 1, tied, leading by 1, leading by 2+) with 5-on-5 shot attempts, shots, goals and expected goals for and against this regular season, plus attempt share and xG share.

- `data/team-score-states.csv` (160 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=team-score-states

### team-shot-zones
Shot zones: one row per team per offensive-zone area (net-front, slot, high slot, faceoff circles, point) with 5-on-5 unblocked shots, goals and expected goals for and against, per game and against the league average for that area, this regular season.

- `data/team-shot-zones.csv` (160 rows, 14 columns)

Live JSON: https://pucknightly.com/api/open?part=team-shot-zones

### team-shot-types
Shot types: one row per team per shot type (wrist, snap, slap, tip-in, backhand, deflected, wrap-around and others) with unblocked attempts, shots on goal, goals, shooting percentage and expected goals, for and against, this regular season.

- `data/team-shot-types.csv` (320 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=team-shot-types

### shot-location-grid
League shot map: one row per 5 x 5 foot cell of the offensive zone (x = distance along the ice with the net at x=89, y = side to side) with this season's 5-on-5 unblocked shots, goals, goal rate and the average Puck Nightly expected-goals value of a shot from there.

- `data/shot-location-grid.csv` (247 rows, 9 columns)

Live JSON: https://pucknightly.com/api/open?part=shot-location-grid

### team-period-splits
Period splits: one row per team per period (1, 2, 3, OT) with goals, shots on goal, shot attempts and expected goals for and against this regular season.

- `data/team-period-splits.csv` (128 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=team-period-splits

### team-home-away
Home and road splits: one row per team per venue (home, away) with record, points percentage, goals, shots and expected goals for and against and xG share this regular season.

- `data/team-home-away.csv` (64 rows, 15 columns)

Live JSON: https://pucknightly.com/api/open?part=team-home-away

### team-rest-splits
Rest effects: one row per team per rest bucket (back-to-back, one day off, two days, three or more) with record, points percentage, goals and expected goals for and against this regular season.

- `data/team-rest-splits.csv` (125 rows, 13 columns)

Live JSON: https://pucknightly.com/api/open?part=team-rest-splits

### head-to-head
Head-to-head: one row per team per opponent met this regular season with games, record, goals, expected goals for and against and the date of the latest meeting.

- `data/head-to-head.csv` (742 rows, 14 columns)

Live JSON: https://pucknightly.com/api/open?part=head-to-head

### team-overtime-shootout
Overtime and shootouts: one row per team with games past regulation, overtime and shootout wins and losses, 3-on-3 overtime goals and expected goals for and against, and shootout attempts and goals for and against, this regular season.

- `data/team-overtime-shootout.csv` (32 rows, 18 columns)

Live JSON: https://pucknightly.com/api/open?part=team-overtime-shootout

### shootout-attempts
Every shootout attempt this season: game, date, order in the shootout, shooter, goalie, teams, shot type and result (goal, saved, missed).

- `data/shootout-attempts.csv` (297 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=shootout-attempts

### team-situational-records
Situational records: one row per team per situation (scored first, allowed first, leading, tied or trailing after one and after two periods, one-goal games, games decided by 3+ goals) with games, wins, losses, overtime losses and points percentage this regular season.

- `data/team-situational-records.csv` (320 rows, 10 columns)

Live JSON: https://pucknightly.com/api/open?part=team-situational-records

### standings-history
Standings by date: one row per team per day with NHL games this regular season, computed from results: cumulative record, points, points percentage, goals, expected goals and league, conference and division rank (by points, then points percentage, then wins, then goal difference; official tie-breakers not applied).

- `data/standings-history.csv` (2400 rows, 20 columns)

Live JSON: https://pucknightly.com/api/open?part=standings-history

### power-rankings
Puck Nightly Power Rankings history: one row per team per weekly edition (every Monday, built only from games played before it) with rank, previous rank, index (50 = league average; 40% points pace, 35% xG share, 15% last-10 form, 10% goal difference) and the inputs.

- `data/power-rankings.csv` (320 rows, 23 columns)

Live JSON: https://pucknightly.com/api/open?part=power-rankings

### predictions
Game predictions log: one row per regular-season game this season with Puck Nightly's pre-game home win probability (our own model from points pace and expected-goals share, no betting odds), both team strength ratings, whether it was frozen before the game (live) or rebuilt walk-forward (backfill), and the result when played.

- `data/predictions.csv` (1344 rows, 17 columns)

Live JSON: https://pucknightly.com/api/open?part=predictions

### prediction-accuracy
Weekly scorecard of the pre-game win model: one row per week (Monday start) with games graded, correct picks, accuracy, Brier score, log loss, average favourite probability and the home win rate.

- `data/prediction-accuracy.csv` (12 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=prediction-accuracy

### model-calibration
Calibration of our three models: one row per model per test per probability bin with the number of cases, the mean predicted probability and what actually happened. Covers the expected-goals model (random and season-forward holdouts), the in-game win probability model and the pre-game win model.

- `data/model-calibration.csv` (38 rows, 9 columns)

Live JSON: https://pucknightly.com/api/open?part=model-calibration

### win-probability-games
Win probability summary of every finished game this season: the winner's lowest in-game win probability (comeback size) and the minute it happened, the excitement index (total movement of the win-probability curve) and the number of lead swings across 50%.

- `data/win-probability-games.csv` (535 rows, 13 columns)

Live JSON: https://pucknightly.com/api/open?part=win-probability-games

### skater-projections
Rest-of-season skater projections from 10,000 simulated seasons: projected goals, assists and points with 10th-90th percentile ranges, games left, per-game rates and the odds of 50 goals, 100 points, the Rocket Richard and the Art Ross.

- `data/skater-projections.csv` (780 rows, 23 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-projections

### player-value
Puck Value: one row per skater with our model's market value (what the league pays on average for the same production), the model inputs per 82 games, cap hit and years left (contract figures from nhl-contracts by EyeWall Analytics, CC0; flagged when estimated), surplus and value percentile at the position. Goalies are excluded.

- `data/player-value.csv` (873 rows, 22 columns)

Live JSON: https://pucknightly.com/api/open?part=player-value

### team-dna
Team DNA: one row per team with eight style traits measured from this regular season's play-by-play (pace, territory, shot quality, lockdown, power play, penalty kill, physical, faceoffs): the raw value, the league percentile and the rank for each.

- `data/team-dna.csv` (32 rows, 26 columns)

Live JSON: https://pucknightly.com/api/open?part=team-dna

### line-combos
Line combinations rebuilt second by second from the official shift charts: one row per forward line or defense pair with at least 10 minutes together at 5-on-5 this season, with minutes, games, shot attempts, expected goals and goals for and against, and shares (games with a published shift chart).

- `data/line-combos.csv` (1377 rows, 20 columns)

Live JSON: https://pucknightly.com/api/open?part=line-combos

### skater-on-ice
On-ice results: one row per skater per team with 5-on-5 minutes, shot attempts, expected goals and goals for and against while he is on the ice, the same for his team without him, and the relative attempt share and xG share (on minus off), this season (games with a published shift chart).

- `data/skater-on-ice.csv` (827 rows, 22 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-on-ice

### chemistry-duos
Chemistry (with-or-without-you): one row per pair of teammates with at least 60 minutes together at 5-on-5 this season, with the pair's xG share together, each player's share without the other, and the chemistry score (together minus apart, shrunk for small samples); games with a published shift chart.

- `data/chemistry-duos.csv` (2572 rows, 18 columns)

Live JSON: https://pucknightly.com/api/open?part=chemistry-duos

### schedule-strength
Strength of schedule: one row per team with our current strength rating, average opponent strength in games played and in games remaining, remaining home, road and back-to-back games, and the rank of the remaining schedule (1 = hardest).

- `data/schedule-strength.csv` (32 rows, 11 columns)

Live JSON: https://pucknightly.com/api/open?part=schedule-strength

### era-adjusted-seasons
Era-adjusted scoring seasons: one row per player per season for the NHL's top career scorers and current stars, with games, goals, assists and points and the same adjusted to a 3.00 goals-per-team-game, 82-game season, plus the league scoring rate, the adjustment factor and age.

- `data/era-adjusted-seasons.csv` (13184 rows, 15 columns)

Live JSON: https://pucknightly.com/api/open?part=era-adjusted-seasons

### era-adjusted-careers
Era-adjusted careers: one row per player (the NHL's top career scorers and current stars) with career totals, era-adjusted goals and points, raw and adjusted points per 82 games, the raw and adjusted all-time rank and the peak adjusted season.

- `data/era-adjusted-careers.csv` (901 rows, 21 columns)

Live JSON: https://pucknightly.com/api/open?part=era-adjusted-careers

### league-scoring-history
League scoring environment by season since 1917-18: teams, scheduled games per team, total goals, goals per team per game and the factor used to adjust a season's scoring to a 3.00-goal, 82-game baseline.

- `data/league-scoring-history.csv` (109 rows, 11 columns)

Live JSON: https://pucknightly.com/api/open?part=league-scoring-history

### skater-scoring-splits
Scoring breakdown: one row per skater with a point this regular season, with goals and assists split by situation (even strength, power play, short-handed), empty-net, overtime and game-opening goals, primary and secondary assists and primary points.

- `data/skater-scoring-splits.csv` (744 rows, 23 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-scoring-splits

### skater-shot-zones
Where each skater shoots from: one row per skater per offensive-zone area (net-front, slot, high slot, faceoff circles, point) with unblocked shots, shots on goal, goals and individual expected goals this regular season.

- `data/skater-shot-zones.csv` (3438 rows, 11 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-shot-zones

### goalie-splits
Goalie splits by situation: one row per goalie per situation (5-on-5, penalty kill, other) with unblocked shots faced, shots on goal, goals against, save percentage, calibrated expected goals against, goals saved above expected and the high-danger (xG >= 0.15) shots, goals and save percentage, this regular season.

- `data/goalie-splits.csv` (241 rows, 14 columns)

Live JSON: https://pucknightly.com/api/open?part=goalie-splits

### team-penalties
Penalties by type: one row per team per infraction with the number taken, the minutes, and the number drawn (taken by opponents in that team's games), this regular season.

- `data/team-penalties.csv` (755 rows, 6 columns)

Live JSON: https://pucknightly.com/api/open?part=team-penalties

### skater-penalties
Discipline: one row per player involved in a penalty this regular season with penalties taken and drawn, the net, penalty minutes, minors, majors and misconducts, and his most frequent infraction.

- `data/skater-penalties.csv` (808 rows, 13 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-penalties

### skater-faceoffs
Faceoffs: one row per player with at least 10 draws this regular season, with faceoffs taken, won and win percentage overall and in the offensive, neutral and defensive zones.

- `data/skater-faceoffs.csv` (326 rows, 17 columns)

Live JSON: https://pucknightly.com/api/open?part=skater-faceoffs

## How to cite
DOI: [10.5281/zenodo.24786156](https://doi.org/10.5281/zenodo.24786156) (Zenodo, always resolves to the latest version)


> Source: Puck Nightly, pucknightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Puck Nightly with a link to https://pucknightly.com.
Full terms: https://pucknightly.com/data-license

```bibtex
@dataset{nhl_analytics_open_data,
  title     = {NHL Analytics Open Data (Puck Nightly)},
  author    = {Puck Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://pucknightly.com/data-license},
  doi       = {10.5281/zenodo.24786156}
}
```

## Notes

- Metrics are computed by Puck Nightly from public game data; definitions and methods are on https://pucknightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
