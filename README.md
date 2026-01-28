# Quantitative Portfolio Construction Pipeline
⚠️ This case study is strictly for educational and research purposes only do not use it wela capital dylk aymchi.
The strategies, methodologies, and results presented here are purely illustrative and should not be used to make real-world investment decisions.
Past performance, simulated or otherwise, does not guarantee future results.

----
This project implements a full **quantitative asset selection and portfolio optimization workflow** using S&P 500 stocks, factor models, clustering, and modern portfolio theory.

The objective is to systematically construct a **monthly rebalanced portfolio** that aims to outperform the S&P 500 on a **risk-adjusted basis**.

---

## 1. Data Collection – S&P 500 Stock Prices

### Description

Historical price data for all S&P 500 constituents is downloaded or loaded. The dataset typically includes daily:

* Open, High, Low, Close prices (OHLC)
* Trading Volume

### Purpose

This data forms the foundation for:

* Return calculations
* Volatility estimation
* Technical indicators
* Liquidity measurement

### Output

A daily panel dataset indexed by **date and ticker**.

---

## 2. Feature Engineering & Technical Indicators

### Description

For each stock, multiple features and indicators are computed from daily price data, such as:

* **Returns** (daily)
* **Volatility** (standard deviation of returns)
* **Momentum indicators** (price performance over different horizons)
* **Technical indicators** (RSI, MACD, moving averages, etc.)
* **Liquidity measures** (average volume, dollar volume)

### Purpose

Raw prices are not suitable for modeling. Feature engineering transforms prices into **descriptive signals** capturing trend, risk, and liquidity characteristics.

### Output

A daily feature matrix for each stock.

---

## 3. Monthly Aggregation & Liquidity Filtering

### Description

Daily features are aggregated to a **monthly frequency**, for example:

* Monthly return
* Monthly volatility (std of daily returns within the month)
* Average monthly trading volume
After aggregation, stocks are ranked by liquidity and only the **top 150 most liquid stocks** are retained.

### Purpose

* Monthly frequency reduces noise and trading costs
* Aligns with factor datasets (Fama–French)
* Liquidity filtering ensures realistic and tradable portfolios

### Output

A monthly dataset containing only highly liquid stocks.

---

## 4. Multi-Horizon Monthly Return Calculation

### Description

For each stock, returns are calculated over multiple lookback horizons:

* 1-month
* 3-month
* 6-month
* 12-month

### Purpose

Different horizons capture different market dynamics:

* Short-term momentum
* Medium-term trends
* Long-term performance persistence

### Output

Extended feature set including multi-horizon return signals.

---

## 5. Fama–French Factor Data & Rolling Betas

### Description

Fama–French factor data is downloaded, including:

* Market excess return (MKT-RF)
* Size (SMB)
* Value (HML)
* Profitability (RMW)
* Investm ent (CMA)

Rolling regressions (e.g. 36 or 60 months) are performed to estimate each stock’s **factor betas**.

### Purpose

Factor betas quantify systematic risk exposure and help distinguish:

* Alpha vs market-driven returns
* Style biases (value, size, profitability, etc.)

### Output

Monthly factor exposure features for each stock.

---

## 6. Monthly K-Means Clustering

### Description

For each month independently:

1. All stock features (returns, volatility, liquidity, factor betas) are standardized
2. A **K-Means clustering algorithm** is fitted
3. Each stock is assigned to a cluster representing similar behavior

### Purpose

* Groups stocks with similar risk-return characteristics
* Unsupervised learning avoids forward-looking bias
* Simplifies the investment universe into interpretable segments

### Output

Monthly cluster labels for each stock.

---

## 7. Asset Selection & Portfolio Optimization

### Description

For each month:

1. One or more clusters are selected based on desired characteristics
2. Stocks within those clusters form the candidate universe
3. Expected returns and covariance matrices are estimated
4. Mean–variance optimization is applied
5. The **maximum Sharpe ratio portfolio** is selected from the efficient frontier

### Purpose

* Clustering improves diversification and reduces dimensionality
* Efficient frontier optimization finds the best risk–return tradeoff
* Sharpe ratio maximization targets superior risk-adjusted performance

### Output

Monthly portfolio weights for all selected assets.

---

## 8. Performance Evaluation & Visualization

### Description

The optimized portfolio’s performance is evaluated and compared against the S&P 500 benchmark using:

* Monthly and cumulative returns
* Volatility and Sharpe ratio
* Drawdowns

### Purpose

To validate whether the strategy:

* Outperforms the market
* Improves risk-adjusted returns
* Maintains stability across market regimes

### Output

Performance charts and comparative visualizations.

---

## Summary

This project implements a **systematic, data-driven investment strategy** that combines:

* Feature engineering
* Factor modeling
* Unsupervised clustering
* Portfolio optimization

The result is a **monthly rebalanced, risk-optimized portfolio** designed to outperform the S&P 500 on a risk-adjusted basis.
