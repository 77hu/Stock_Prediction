<h1 align="center">📈 Stock_Prediction — AAPL & SPY Historical Price Dataset</h1>

<p align="center">
  <b>A clean, ready-to-use historical daily OHLCV dataset for stock-price-prediction research: Apple (AAPL, ~27 years) and the S&amp;P 500 ETF (SPY, ~15 years)</b><br>
  <em>direction classification · price regression · volatility forecasting · Yahoo-Finance-format CSV</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Format-CSV-150458?logoColor=white" alt="CSV">
  <img src="https://img.shields.io/badge/Data-AAPL_SPY-2C3E50?logoColor=white" alt="AAPL SPY">
  <img src="https://img.shields.io/badge/Frequency-Daily_OHLCV-3498DB?logoColor=white" alt="Daily OHLCV">
</p>

<p align="center">
  <b>English</b> | <a href="README_zh.md">中文文档</a>
</p>

---

## What is Stock_Prediction?

**Stock_Prediction** is a **historical stock-price dataset** assembled for quantitative-finance and time-series prediction research. It contains two Yahoo-Finance-format CSV files: **AAPL** (Apple Inc., ~5,256 daily rows from ~1998) and **SPY** (the S&P 500 ETF, ~2,517 daily rows from ~2010, including dividends and splits). The pair supports studying an individual large-cap stock against its market benchmark, and is suitable for **direction prediction** (up/down classification), **price prediction** (regression), and **volatility forecasting**. This repository provides the cleaned data foundation — modeling code is left to the researcher.

## 📊 Contents

| File | Rows | Coverage | Columns | Notes |
|:---|:---:|:---|:---|:---|
| `AAPL.csv` | ~5,256 | ~1998 → | Date, Open, High, Low, Close, Volume | standard OHLCV |
| `spy.csv` | ~2,517 | ~2010 → | date, open, high, low, close, volume, dividends, splits | includes dividends & splits for adjusted-return calc |

## 🚀 Quick Start

```python
import pandas as pd

aapl = pd.read_csv('AAPL.csv', parse_dates=['Date'], index_col='Date')
spy  = pd.read_csv('spy.csv',  parse_dates=['date'], index_col='date')

print(aapl.tail())
print(spy.tail())
```

### Example feature engineering

```python
import numpy as np
df = aapl.copy()
df['MA5']  = df['Close'].rolling(5).mean()
df['MA20'] = df['Close'].rolling(20).mean()
df['return']     = df['Close'].pct_change()
df['log_return'] = np.log(df['Close'] / df['Close'].shift(1))
```

## 🎯 Supported Prediction Tasks

| Task | Target | Type |
|:---|:---|:---|
| Direction prediction | Next-day up/down | Binary classification |
| Price prediction | Next-day close | Regression |
| Volatility forecasting | Future volatility | Regression |

## 🛠️ Data Format

Yahoo-Finance standard CSV · daily OHLCV · `pandas`-ready — stock prediction, quantitative finance, time-series forecasting, financial machine learning, AAPL, S&P 500 / SPY.

## ❓ FAQ

### Is this data adjusted for splits and dividends?

`spy.csv` includes explicit `dividends` and `splits` columns so you can compute adjusted returns yourself. `AAPL.csv` is standard OHLCV — note that Apple had multiple stock splits in the covered period, so verify whether the prices are split-adjusted for your use case before modeling.

### Why both AAPL and SPY?

AAPL is one of the largest individual stocks and SPY tracks the S&P 500, so the overlapping period (2010–present) lets you study a single stock relative to its market benchmark — e.g. beta, relative strength, or hedged strategies.

## ⚠️ Status & Limitations

- Dataset only — no modeling or backtesting code is included yet.
- Missing-value / outlier checks and split-adjustment verification are left to the user.

## 📄 License

For learning and research purposes. Market data is subject to its original provider's terms. © [77hu](https://github.com/77hu)

---

<p align="center">
  If this dataset was useful for your research, a ⭐ star helps others find it.<br>
  <sub><a href="README_zh.md">中文文档：数据规格与特征工程示例</a></sub>
</p>
