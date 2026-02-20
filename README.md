# Bitcoin Volatility Modelling: EGARCH & DCC-GARCH

Replication code for Chapter 6 of *Bitcoin in the Macroeconomic Landscape: Price Determinants, Regime Dynamics, and Volatility Modelling*.

## Background

This chapter models Bitcoin return volatility using EGARCH(1,1) with Student-t innovations and exogenous regressors, and estimates dynamic conditional correlations (DCC-GARCH) between Bitcoin and traditional assets. The EGARCH specification captures the leverage effect (asymmetric impact of positive vs. negative shocks on volatility) without non-negativity constraints. The DCC-GARCH model (Engle 2002) tracks time-varying co-movements between Bitcoin, gold, oil, and the S&P 500 across different market regimes.

## Data

Raw data files are **not included** in this repository. Run `ch6_data_pipeline.ipynb` to regenerate them from public APIs (requires an internet connection and a FRED API key).

- **Output file:** `ch6_data_api.csv`
- **Sample period:** 2015-01-05 to 2026-02-09 (daily, n = 4,054)
- **Variables (15 levels + 15 transforms = 30 columns)**

### Data Sources

| Category | Variables | Provider | Method |
|----------|-----------|----------|--------|
| Financial Markets | BTC, Gold, Oil, SP500, VIX, MSCI | Yahoo Finance | `yfinance` — automatic |
| Interest Rates | 10Y T-Bond, 3M T-Bill | Yahoo Finance | `yfinance` — automatic |
| Macro | CPI | FRED (`CPIAUCSL`) | `fredapi` — requires API key |
| Crypto Network | Hashrate, Volume, Addresses, Transactions | blockchain.com | `requests` — automatic |
| Sentiment | Google Trends ("Bitcoin") | Google Trends | `pytrends` — automatic (with rate limiting) |

### Reproduce the dataset

```bash
# Set your FRED API key (get one free at https://fred.stlouisfed.org/docs/api/api_key.html)
cp .env.example .env
# Edit .env and paste your key

pip install -r requirements.txt
jupyter notebook ch6_data_pipeline.ipynb
```

## Repository Structure

```
.
├── README.md                 # This file
├── .env.example              # Template for API keys
├── .gitignore                # Excludes data files and secrets
├── requirements.txt          # Python dependencies
├── ch6_data_pipeline.ipynb   # Data collection and transformation pipeline
├── ch6_egarch.ipynb          # EGARCH modelling: baseline, distribution comparison, exogenous regressors
└── ch6_dcc_garch.ipynb       # DCC-GARCH: dynamic correlations (Python + R via rpy2)
```

`*.csv` files are excluded from version control. Run the data pipeline notebook to regenerate.

## How to Run

### Prerequisites

- Python 3.11+
- R 4.x with `rugarch` and `rmgarch` packages (for DCC-GARCH only)
- Install dependencies: `pip install -r requirements.txt`

### Notebooks (run in order)

1. **`ch6_data_pipeline.ipynb`** — Fetches raw data from APIs, computes log returns and first differences, exports `ch6_data_api.csv`.
2. **`ch6_egarch.ipynb`** — Estimates GARCH, GJR-GARCH, and EGARCH models with Normal/Student-t/Skew-t distributions. General-to-specific variable selection. Model diagnostics and 10-day volatility forecast.
3. **`ch6_dcc_garch.ipynb`** — Estimates DCC-GARCH(1,1) via R's `rmgarch` package (called from Python using `rpy2`). Visualises time-varying correlations across market regimes.

## Key Findings

- **Student-t distribution dominates**: EGARCH(1,1) + Student-t outperforms Normal and Skew-t specifications by AIC/BIC (estimated degrees of freedom nu ≈ 2.8, indicating extremely heavy tails).
- **Five significant mean-equation drivers**: Gold (+), VIX (-), trading volume (+), transaction count (+), and CPI (+) all significantly affect daily BTC returns in the final parsimonious EGARCH model.
- **High volatility persistence**: beta ≈ 0.986, implying shocks to volatility decay slowly.
- **ARCH effects fully captured**: Ljung-Box tests on squared standardised residuals show no remaining ARCH effects (p > 0.38 at all lags).
- **DCC regime variation**: BTC-Gold and BTC-SP500 correlations increased during COVID-19 and the 2022 crypto winter, consistent with contagion effects.

## Thesis Reference

Chapter 6: *Volatility Modelling of Bitcoin Returns: GARCH Family Analysis and Dynamic Conditional Correlations*
