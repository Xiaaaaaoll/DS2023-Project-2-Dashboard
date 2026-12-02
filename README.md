# What Makes a Video Game a Hit?

DS 2023 Project 2 dashboard (Video Game Group).

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Xiaaaaaoll/DS2023-Project-2-Dashbaord/HEAD?urlpath=voila%2Frender%2Fdashboard.ipynb)

**Live dashboard:** https://mybinder.org/v2/gh/Xiaaaaaoll/DS2023-Project-2-Dashbaord/HEAD?urlpath=voila%2Frender%2Fdashboard.ipynb
(the first launch can take a few minutes while Binder builds the environment)

An interactive Voilà dashboard that explores how platforms, regions, reviews and publishers relate to
video game sales, using the [Video Game Sales with Ratings](https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings)
dataset (VGChartz sales + Metacritic scores, December 2016).

## Research questions
1. How have sales of the major platforms changed from 1995 to 2015?
2. Do North America, Europe and Japan prefer different genres?
3. Do games with higher critic scores sell more?
4. Do critics and players agree on how good a game is?
5. Which publishers sell the most, and what do they focus on?

## Files
- `dashboard.ipynb`: the dashboard notebook (pandas, Plotly, ipywidgets)
- `data/Video_Games_Sales_as_at_22_Dec_2016.csv`: the dataset from Kaggle
- `requirements.txt`, `runtime.txt`: environment for Binder

## Run locally
```bash
pip install -r requirements.txt
voila dashboard.ipynb
```
