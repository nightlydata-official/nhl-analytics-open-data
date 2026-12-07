
# NHL Analytics Open Data (Puck Nightly)

Weekly NHL shots with expected goals, team and player xG, goalie GSAx and playoff odds. Updated every week from the live data on [pucknightly.com](https://pucknightly.com/data-license?utm_source=github).

Last update: **2026-12-07** · 8 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/nhl-analytics-open-data/main/data/"
df = pd.read_csv(base + "shots.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/nhl-analytics-open-data", "shots")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/nhl-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/nhl-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/nhl-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786156
- Live JSON API: https://pucknightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### shots
Every unblocked shot of the season: coordinates (attacking right, net at x=89), shot type, strength, empty net, goal and the Puck Nightly expected-goals value.

- `data/shots.csv` (40104 rows, 16 columns)

Live JSON: https://pucknightly.com/api/open?part=shots

### games
Every finished game: score, ending, shots on goal and expected goals for both teams.

- `data/games.csv` (481 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=games

### teams
Team season metrics: record, expected goals for and against (all situations and 5-on-5), Corsi at 5-on-5, finishing against expected.

- `data/teams.csv` (32 rows, 23 columns)

Live JSON: https://pucknightly.com/api/open?part=teams

### skaters
Skater season stats with individual expected goals (ixG) and goals above expected.

- `data/skaters.csv` (807 rows, 18 columns)

Live JSON: https://pucknightly.com/api/open?part=skaters

### goalies
Goalie season stats with goals saved above expected (GSAx), calibrated to league scoring.

- `data/goalies.csv` (80 rows, 12 columns)

Live JSON: https://pucknightly.com/api/open?part=goalies

### playoff-odds
Playoff odds from 10,000 season simulations: projected points, 10th-90th percentile, playoff, division and Presidents Trophy odds.

- `data/playoff-odds.csv` (32 rows, 11 columns)

Live JSON: https://pucknightly.com/api/open?part=playoff-odds

### milestones
Career milestones players are closest to, with the season pace and games to go.

- `data/milestones.csv` (270 rows, 9 columns)

Live JSON: https://pucknightly.com/api/open?part=milestones

### goalie-wall
Goalie Wall: save percentage, league save percentage from the same zone and goals saved above expected for every goalie in nine shot-origin zones (depth x glove side / middle / blocker side), this season and the last two seasons. Shot origin only: the NHL feed has no net-entry location.

- `data/goalie-wall.csv` (1665 rows, 21 columns)

Live JSON: https://pucknightly.com/api/open?part=goalie-wall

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
