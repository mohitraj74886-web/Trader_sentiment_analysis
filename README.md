# Trader Performance vs Market Sentiment
### Primetrade.ai — Data Science Intern Assignment

---

## What this project is about

We look at whether Bitcoin's daily Fear/Greed sentiment actually changes how traders behave on Hyperliquid — and whether those behavioral shifts translate into better or worse outcomes. The short answer: yes, meaningfully so.

---

## Project Structure

```
├── trader_sentiment_analysis.ipynb   # Main notebook (all analysis + model)
├── fear_greed_index.csv              # Bitcoin Fear/Greed Index (daily)
├── historical_data.csv               # Hyperliquid trade-level data
├── charts/                           # Auto-saved output charts
└── README.md
```

---

## Setup

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

---

## How to Run

1. Place both CSV files in the same directory as the notebook
2. Update the filename on the trader data load line if needed (search for `historical_data.csv`)
3. Run all cells top to bottom — each section builds on the previous

```bash
jupyter notebook trader_sentiment_analysis.ipynb
```

---

## What Each Section Does

| Section | What it covers |
|---|---|
| **Part A** | Data loading, cleaning, timestamp parsing, merging on date, feature engineering |
| **Part B — Q1** | PnL & win rate differences across Fear/Greed/Neutral days (with Mann-Whitney U test) |
| **Part B — Q2** | Trade frequency, position sizing, long/short bias shifts by sentiment |
| **Part B — Q3** | Three trader segments: Frequent/Infrequent, Consistent Winner/Loser/Mixed, Whale/Retail |
| **Part B — Insights** | 3 chart-backed insights with interpretation |
| **Part C** | Two actionable strategy recommendations |
| **Bonus** | Gradient Boosting model predicting next-day profitability from sentiment + behavior features |

---

## Key Findings

1. **Greed days = higher PnL but bigger drawdown risk** — the edge is real but so is the volatility
2. **Traders go longer and trade bigger on Greed days** — sentiment drives measurable behavioral changes
3. **Frequent traders amplify sentiment the most** — best segment to target with sentiment-aware position rules

---

## Strategy Recommendations

- **Sentiment-Gated Sizing**: Cut position sizes ~30% on Fear days, shift long→short bias
- **Activity Filter**: Traders with <45% win rate over 30 days should reduce frequency during Extreme Fear (F/G < 25)

---

## Model Performance

A Gradient Boosting classifier predicts next-day profitability.
Sentiment features rank in the top predictors alongside win rate and trade count.
AUC reported in notebook output.
