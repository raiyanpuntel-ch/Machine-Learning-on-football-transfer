# Machine Learning on Football Transfers

This repository contains part of the code from my master's thesis, with a few modifications for readability. The thesis document is not published here. My code is using machine learning on player and team statistics from Europe's top five leagues (Premier League, La Liga, Serie A, Bundesliga, Ligue 1) to understand what drives a team's win ratio and to estimate what players are worth on the transfer market concentrating then on the Premier League only. We then try to compare players and make transfer between team and see how similar players will have an impact on their new team's win ratio.

**Everything is in one notebook: [`football_transfer_analysis.ipynb`](football_transfer_analysis.ipynb).**

## The three parts

| Part | Question | Main methods |
|---|---|---|
| 1 | Which team statistics best predict a team's win ratio? | Linear regression, stepwise selection, Lasso/Ridge, regression trees, random forest, gradient boosting, SVR, k-NN, all compared on the same test set |
| 2 | What types of players exist in each position, and how would a transfer change a team's win ratio? | PCA per position (defenders, midfielders, attackers), k-means clustering, player similarity, binomial GLM to simulate transfers |
| 3 | Can a player's market value be predicted from his performance? Who is over- or under-valued? | Same regression models as part 1, then actual vs predicted value with gradient boosting |

## Data

All data is in the [`data/`](data/) folder:

| File | Contents | Source |
|---|---|---|
| `2021-2022 Football Player Stats.csv` | ~2,900 players, 143 per-90-minute statistics | Kaggle (FBref data) |
| `2021-2022 Football Team Stats.csv` | 98 teams: results, goals, xG | Kaggle (FBref data) |
| `transfer_values_2023.csv` | ~10,700 players: market value (June 2023), appearances, injuries, awards | Kaggle (Transfermarkt data) |

## Project structure

```
├── football_transfer_analysis.ipynb  # the full analysis (parts 1 to 3)
├── data/                             # input datasets (CSV)
├── requirements.txt                  # Python packages needed
└── README.md
```

## How to run

1. Install [Anaconda](https://www.anaconda.com/download) (it includes everything in `requirements.txt`), or install the packages yourself:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `football_transfer_analysis.ipynb` in Jupyter.
3. Choose **Run → Run All Cells**. A full run takes about 6 minutes because of the grid searches. Results are reproducible: a fixed random seed is used everywhere.

## Author

Raiyan Puntel
