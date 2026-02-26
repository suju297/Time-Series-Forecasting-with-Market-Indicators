# Time Series Forecasting with Market Indicators

Forecasting Tesla (`TSLA`) adjusted close price using macro-finance indicators, market factors, and alternative assets, followed by backtesting of model-driven trading strategies.

## Project Summary

This project builds an end-to-end forecasting and trading workflow:

- Collects data from Yahoo Finance, FRED, Fama-French factors, and the ADS Business Conditions Index
- Builds a unified feature mart for `2020-01-01` to `2023-12-31`
- Performs feature engineering and missing-data handling
- Compares regression and tree-based models
- Tunes Random Forest and XGBoost with grid search
- Backtests rolling-window trading strategies and compares against buy-and-hold
- Explores PCA, clustering, market-regime detection, and Kalman filtering

The main analysis is implemented in the notebook:

- `Final_Project.ipynb`

## Key Results (from notebook runs)

### EDA Highlights (competitor analysis example run)

Example competitor-analysis run (`126` daily observations) compared `TSLA` with `RIVN`, `LCID`, `NIO`, `GM`, and `F` using Yahoo Finance data.

- `TSLA` had the highest mean daily return in the peer set (`0.007889`) with high volatility (`std = 0.043872`)
- `RIVN` and `LCID` were more volatile than `TSLA` (`std = 0.047868` and `0.052155`)
- `F` showed the strongest left-tail / extreme-event behavior (`skew = -3.221326`, `kurtosis = 20.445767`)
- Pairwise correlations with `TSLA` were moderate (`0.12` to `0.28`), while `GM`-`F` was the strongest pair (`0.65`)
- 1-day lagged correlations with `TSLA` were in the range of approximately `-0.07` to `0.05`
- Rolling 30-day correlations changed materially over time across peers

### Predictive Performance

- Best target transformation: `log`
- Random Forest test RMSE improved from `26.97` (baseline) to `13.05` (tuned)
- XGBoost test RMSE improved from `14.81` (baseline) to `9.10` (tuned)

### Backtesting (rolling window)

- Random Forest strategy PnL: `$76,070.47` vs buy-and-hold `$21,500.47`
- XGBoost strategy PnL: `$102,941.55` vs buy-and-hold `$21,500.47`
- XGBoost trade win rate: `57.25%` (notebook output)

These values are generated from the notebook's backtest assumptions.

## Methodology Overview

### 1. Competitor Analysis (EDA)

Tesla was compared against:

- `RIVN`, `LCID`, `NIO`, `GM`, `F`

Analyses included:

- Daily return statistics
- Skewness and kurtosis
- Distribution plots (normal vs t-distribution overlays)
- Correlation heatmap
- 30-day rolling correlations
- Lagged correlations
- PCA + KMeans clustering
- Bollinger Bands for TSLA

Example charts generated in the notebook (shared outputs):

- Daily-return summary statistics, skewness, and kurtosis tables
- Kernel density overlays for peer returns
- Histogram + normal / t-distribution fits
- Correlation heatmap and 30-day rolling correlation plots
- Lagged-correlation summary printout
- PCA clustering scatter plot
- Tesla Bollinger Bands
- SP500 + `SMA_20`, SP500 volatility, and Tesla vs SP500 macro-event overlays

EDA and output screenshots (saved from notebook outputs):

1. Summary statistics, skewness, and kurtosis output
![Summary statistics, skewness, and kurtosis](assets/eda/01_summary_statistics_and_moments.png)

2. Kernel density of daily returns
![Kernel density of daily returns](assets/eda/02_kernel_density_daily_returns.png)

3. Histogram and distribution fits
![Histogram and distribution fits](assets/eda/03_histogram_and_distribution_fits.png)

4. Correlation matrix heatmap
![Correlation matrix heatmap](assets/eda/04_correlation_matrix_heatmap.png)

5. 30-day rolling correlation between TSLA and competitors
![30-day rolling correlation](assets/eda/05_rolling_correlation_30d.png)

6. Lagged correlation output
![Lagged correlation output](assets/eda/06_lagged_correlation_output.png)

7. PCA/KMeans clustering of stocks based on returns
![PCA KMeans clustering](assets/eda/07_pca_kmeans_clustering.png)

8. Tesla Bollinger Bands
![Tesla Bollinger Bands](assets/eda/08_tesla_bollinger_bands.png)

9. SP500 and 20-day SMA with macro-event overlays
![SP500 and 20-day SMA with event overlays](assets/eda/09_sp500_sma20_with_events.png)

10. SP500 volatility with macro-event overlays
![SP500 volatility with event overlays](assets/eda/10_sp500_volatility_with_events.png)

11. Tesla vs SP500 (actual values) with macro-event overlays
![Tesla vs SP500 actual values](assets/eda/11_tesla_vs_sp500_actual_values.png)

### 2. Feature Mart Creation

The notebook merges:

- `SP500` (FRED)
- Tesla OHLCV (`Open`, `High`, `Low`, `Adj Close`, `Volume`)
- Fama-French 5 factors (`Mkt-RF`, `SMB`, `HML`, `RMW`, `CMA`, `RF`)
- ADS Index
- FRED macro/market indicators (rates, FX, commodities, VIX, crypto proxies, AMERIBOR)

Derived features include:

- `SMA_20`
- `Volatility` (20-day rolling standard deviation)

### 3. Modeling and Feature Selection

Models explored include:

- OLS
- Ridge
- Lasso
- Elastic Net
- LARS
- Gradient Boosting
- Random Forest
- XGBoost

Advanced modeling/backtesting section includes:

- PCA feature compression
- Feature clustering
- Gaussian Mixture market regime identification
- Regime-aware linear / elastic net / polynomial regression
- Kalman filter benchmark

## Repository Structure

- `Final_Project.ipynb` - main notebook containing EDA, feature engineering, modeling, and backtesting
- `assets/eda/` - screenshots of notebook outputs and EDA charts used in the README
- `requirements.txt` - Python dependencies used by the notebook
- `.env.example` - example environment variable template (FRED API key)
- `.gitignore` - common local/generated files to exclude from git

## Setup and Run

### 1. Clone the repository

```bash
git clone https://github.com/suju297/Time-Series-Forecasting-with-Market-Indicators.git
cd Time-Series-Forecasting-with-Market-Indicators
```

### 2. Create a virtual environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure your FRED API key

Create a FRED API key from the [FRED website](https://fred.stlouisfed.org/).

```bash
export FRED_API_KEY="your_key_here"
```

### 4. Download external files used by the notebook

You will need to supply:

- Fama-French 5 Factors daily CSV
- ADS Index Excel file

Then update the paths in the setup cell of `Final_Project.ipynb`.

### 5. Run the notebook

Open `Final_Project.ipynb` in Jupyter or Google Colab and run cells in order.

## Data Sources

- Yahoo Finance (`yfinance`) for Tesla and competitor stock data
- FRED for macro-finance variables and `SP500`
- Kenneth French Data Library for Fama-French factors
- Philadelphia Fed ADS Index (Excel file)

## Important Notes / Limitations

- Backtest logic is educational/research-oriented and does not model transaction costs, slippage, taxes, or execution constraints.
- Some notebook sections were built in Google Colab and may require path adjustments for local execution.
- This repository intentionally avoids storing secrets; the FRED API key must be supplied via environment variable.
- The competitor-analysis EDA section uses a rolling "last 6 months" download window in the notebook, so the exact dates/plots will vary depending on when the notebook is run.
- The Tesla vs SP500 chart in the EDA section uses raw price/index levels (not normalized to a common base).
