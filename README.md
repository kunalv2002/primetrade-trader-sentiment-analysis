# 📈 Trader Performance vs Market Sentiment Analysis
### Primetrade.ai – Data Science Internship Assignment

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas">
  <img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?logo=numpy">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-orange">
  <img src="https://img.shields.io/badge/Seaborn-Statistical%20Plots-purple">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-red?logo=scikit-learn">
</p>

---

## 📌 Project Overview

This project investigates the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **trader performance on Hyperliquid**.

The objective is to determine:

- How market sentiment impacts profitability.
- Whether traders change their behavior during Fear and Greed periods.
- Which trader segments perform better.
- Actionable trading strategies based on sentiment analysis.

---

# 📊 Datasets

## 1️⃣ Bitcoin Market Sentiment Dataset
Contains daily market sentiment labels:

- Fear
- Extreme Fear
- Neutral
- Greed
- Extreme Greed

### Download Link
https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing

---

## 2️⃣ Hyperliquid Historical Trader Dataset

Contains:

- Account
- Coin
- Execution Price
- Size USD
- Side
- Timestamp
- Closed PnL
- Transaction information

### Download Link
https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing



---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/primetrade-trader-sentiment-analysis.git

cd primetrade-trader-sentiment-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch notebook:

```bash
jupyter notebook
```

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Programming |
| Pandas | Data Processing |
| NumPy | Numerical Computing |
| Matplotlib | Visualization |
| Seaborn | Statistical Charts |
| Scikit-Learn | Machine Learning |
| Jupyter Notebook | Analysis |

---

# 📈 Methodology

## Data Preparation

✔ Dataset loading

✔ Missing value analysis

✔ Duplicate analysis

✔ Timestamp conversion

✔ Date alignment

✔ Dataset merging

---

## Feature Engineering

Created the following metrics:

- Daily PnL per trader
- Win Rate
- Average Trade Size
- Trade Frequency
- Long/Short Ratio
- Drawdown Proxy

---

# 📊 Exploratory Data Analysis

The following visualizations were created:

### Closed PnL by Sentiment
![PnL](images/pnl_sentiment.png)

---

### Trade Frequency by Sentiment
![Trades](images/trade_frequency.png)

---

### Correlation Heatmap
![Correlation](images/correlation_heatmap.png)

---

# 👥 Trader Segmentation

### Frequent vs Infrequent Traders

Traders were segmented based on trading activity.

### Winners vs Losers

Traders were segmented based on cumulative profitability.

---

# 🔍 Key Insights

### Insight 1
Trader profitability changes significantly across market sentiment regimes.

---

### Insight 2
Trading activity tends to increase during Greed and Extreme Greed periods.

---

### Insight 3
Frequent traders exhibit different profitability patterns compared to infrequent traders.

---

# 💡 Strategy Recommendations

## Strategy 1

During Fear or Extreme Fear periods:

- Reduce position size
- Avoid overtrading
- Focus on capital preservation

---

## Strategy 2

During Greed periods:

- Increase participation only for historically profitable traders
- Maintain strict risk management

---

# 🚀 Future Improvements

- Predictive model for profitability prediction
- Trader clustering
- Interactive Streamlit dashboard
- Risk-adjusted performance metrics

---

# 📄 Report

The complete report can be found here:

```text
report.pdf
```

---

# 📬 Author

## Kunal

B.Tech Artificial Intelligence & Data Science

Vivekananda Global University, Jaipur

Email:
kunalkargwal24@gmail.com

GitHub:
https://github.com/yourusername

LinkedIn:
https://linkedin.com/in/yourprofile

---

# ⭐ If you found this project useful, please give it a star!
