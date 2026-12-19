# Economic Uncertainty and Prediction Market Accuracy

> **Full analysis, visualizations, and statistical findings:** See [`03-FinalProject.ipynb`](./03-FinalProject.ipynb)

## Overview

Prediction markets like Kalshi translate collective beliefs into implied probabilities for major macroeconomic releases—such as CPI inflation, Federal Reserve rate decisions, payrolls, and GDP. This project investigates a core question: when financial markets are volatile, do macroeconomic prediction markets become less accurate—especially on low-probability "longshot" outcomes?

To test this, we paired archived binary macroeconomic contracts from Kalshi with daily CBOE Volatility Index (VIX) readings from FRED across 7-, 14-, and 30-day pre-resolution horizons, evaluating performance across three lenses:
* **Brier Loss** — Overall probabilistic accuracy
* **Expected Calibration Error (ECE)** — Systematic alignment between implied probabilities and realized frequencies
* **Favorite-Longshot Bias** — Tail-risk mispricing on low-probability ($`\le 10\%`$) contracts

---

## Data & Methodology

* **Data Sources:** Programmatically collected via the [Kalshi Trade API](https://docs.kalshi.com/welcome) (12 settled macroeconomic series) and [FRED (`VIXCLS`)](https://fred.stlouisfed.org/series/VIXCLS).
* **Pipeline Highlights:** Multi-threaded, rate-limited API ingestion with local disk caching, strict no-lookahead horizon matching, and quote-quality filtering (removing stale, boundary, and wide-spread contracts).
* **Full Results:** Open [`03-FinalProject.ipynb`](./03-FinalProject.ipynb) to explore the complete data pipeline, exploratory data analysis, calibration diagrams, VIX-band breakdowns, and statistical conclusions.

---

## Repository Structure

```text
.
├── 03-FinalProject.ipynb   # Complete data pipeline, EDA, visualizations, and findings
├── data/
│   ├── 00-raw/             # Cached raw API snapshots
│   └── 02-processed/       # Cleaned forecast, quote, and coverage CSVs
└── README.md
```

Originally developed as a collaborative data science project at UC San Diego (COGS 108).
