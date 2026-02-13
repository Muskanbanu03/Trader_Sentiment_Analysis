# Trader Performance vs Market Sentiment Analysis

## Objective
This project analyzes how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid.

The goal is to uncover behavioral patterns and derive actionable trading insights.

---

## Datasets Used

1. Bitcoin Fear/Greed Index
2. Historical Trader Data (Hyperliquid)

---

## Methodology

### 1. Data Preparation
- Cleaned column names
- Converted timestamps to daily level
- Merged datasets on date
- Checked missing values and duplicates

### 2. Feature Engineering
Created key metrics:
- Daily PnL per trader
- Win rate
- Trade frequency
- Risk exposure (Size USD used as proxy for leverage)
- Long/Short ratio

### 3. Sentiment-Based Analysis
Compared:
- Average PnL
- Win rate
- PnL volatility
- Trade size behavior
- Directional bias

### 4. Trader Segmentation
Segmented traders into:
- High vs Low Risk Exposure
- Frequent vs Infrequent Traders
- Consistent vs Inconsistent Performers

---

## Key Insights

1. Trader performance declines during Fear regimes, with lower average PnL and higher volatility.
2. Risk exposure increases during Greed periods, indicating sentiment-driven risk appetite.
3. High-risk traders experience amplified losses during Fear periods.
4. Long bias strengthens during Greed regimes.

---

## Strategy Recommendations

1. Reduce risk exposure during Fear periods to protect downside.
2. Increase activity selectively during Greed regimes for consistent performers.
3. Avoid aggressive high-exposure strategies during negative sentiment cycles.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn (optional modeling)

---

## How to Run

1. Clone repository
2. Install dependencies:
