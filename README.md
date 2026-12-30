# 📊 Twitch Viewer Behavior Analytics

An end-to-end data analytics project on **8.6 years of my own Twitch viewing history** (October 2017 to May 2026): from the raw platform export, through cleaning, EDA, feature engineering and behavioral analysis, to a live interactive dashboard.

### 🔗 [Open the live dashboard](https://eduquxcpsukcvlgvwjrgax.streamlit.app/)

![Dashboard overview](images/overview.png)

---

## Key findings

| Metric | Result |
|---|---|
| Total time watched | **5,546 hours** across 1,273 channels |
| Sessions recorded | **28,417** (average 11.7 minutes) |
| Most-watched channel | **caedrel**, 33.2% of all hours |
| Top content | **League of Legends**, 56.9% of sessions |
| Peak year | **2024** (1,823 hours) |
| Platform shift | Android to web from **2022** |
| Binge days (3+ hours) | **21%** of days |

---

## Project stages

| Stage | What it covers | Output |
|---|---|---|
| 1 | Data inspection of the raw Twitch export | `Notebooks/01_data_inspection.ipynb` |
| 2 + 2b | Data cleaning (minute-watched and video-play data) | `Notebooks/02_data_cleaning.ipynb`, `Notebooks/02b_video_play_cleaning.ipynb` |
| 3 | Exploratory data analysis | `Notebooks/03_eda.ipynb` |
| 4 | Feature engineering (29,443 rows × 36 features, daily aggregates with rolling windows) | `Notebooks/04_feature_engineering.ipynb` |
| 5 | Behavioral analytics (loyalty, binge patterns, esports seasons) | `Notebooks/05_behavioral_analytics.ipynb` |
| 6 | 12 interactive Plotly charts built as reusable functions | `Notebooks/06_visualizations.ipynb` |
| 7 | Streamlit dashboard with 6 tabs, deployed on Streamlit Cloud | `stage7/app.py`, `stage7/charts.py` |

---

## Dashboard

Six tabs: **Overview, Loyalty, Content, Platform, Discovery, Binge**.

| # | Chart | Tab |
|---|---|---|
| V1 | Viewer lifecycle bubble | Overview |
| V2 | Rolling engagement timeline | Overview |
| V11 | Year-over-year change | Overview |
| V3 | Channel loyalty heatmap | Loyalty |
| V4 | Channel portfolio sunburst | Loyalty |
| V5 | LoL esports calendar | Content |
| V6 | Game genre treemap | Content |
| V12 | Monthly engagement heatmap | Content |
| V7 | Platform divergence | Platform |
| V8 | Hour × day heatmap | Platform |
| V9 | Stream discovery funnel | Discovery |
| V10 | Binge calendar heatmap | Binge |

---

## Tech stack

Python · Pandas · NumPy · Plotly · Streamlit · Jupyter

## Run it locally

```bash
git clone https://github.com/Zulmajdi99/Twitch-Analytics.git
cd Twitch-Analytics
pip install -r stage7/requirements.txt
streamlit run stage7/app.py
```

The app opens at http://localhost:8501.

## Repository structure

```
Twitch-Analytics/
├── README.md
├── images/           ← dashboard screenshots
├── Notebooks/          ← stages 1 to 6 (01_ to 06_)
└── stage7/           ← stage 7: the dashboard
    ├── app.py          ← Streamlit dashboard
    ├── charts.py       ← 12 chart functions
    ├── requirements.txt
    └── Data/           ← cleaned and engineered CSVs
```

## Next steps

- Time series forecast of viewing hours for 2026 to 2027 (Prophet vs SARIMA)
- Binge-day classifier and channel clustering
- Date range filter and chart export in the dashboard

---

*Data: my personal Twitch account data export. No other users' data is included.*
