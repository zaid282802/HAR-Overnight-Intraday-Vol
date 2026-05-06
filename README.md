# Overnight vs Intraday Volatility

Does splitting daily realized variance into overnight + intraday components beat pooled HAR? Walk-forward forecasts on 5 tickers, 2000–2026, plus a vol-threshold trading rule.

Group project for Financial Time Series, Rutgers MQF, Spring 2026. Group members: Aryan, Krishna Raya, Hemanth, Zaid Annigeri.

## Headline results

- **HAR-D (decomposed) beats HAR-RV (pooled) on QLIKE across all 5 tickers** (SPY, QQQ, IWM, AAPL, JPM). SPY HAR-D QLIKE −8.503 vs HAR-RV −8.486.
- **Overnight-shuffle placebo confirms the decomposition signal** is real, not noise: real model beats ≥95% of 25 shuffles on 4 of 5 tickers.
- **Vol-threshold strategy** (long SPY when forecast annualised vol <20%, cash otherwise, 5 bps round-trip): HAR-D **0.77 Sharpe with −16.8% max drawdown** vs buy-and-hold 0.84 / −24.2%.
- **Extensions:** cross-estimator HAR (Parkinson, Garman-Klass, EWMA, GARCH) and HAR-D + VIX hybrid both improve QLIKE further.

See `report/final_report.pdf` for the full 15-page write-up.

## Quick start

```
pip install -r requirements.txt
jupyter notebook pipeline.ipynb
```

Run the cells top to bottom. Each section corresponds to one analysis step. All outputs land in `results/`.

The notebook has 8 sections:

```
1. Download data (Yahoo OHLC + FRED DGS3MO)
2. EDA (summary stats, ACF, OV/IV plots)
3. HAR fit + walk-forward forecasts (HAR-RV, HAR-OV, HAR-D)
4. Threshold strategy backtest
5. Robustness (subperiods, sensitivity, rolling coefs)
6. Placebo test (overnight shuffle)
7. Cross-estimator HAR (Parkinson, Garman-Klass, EWMA, GARCH)
8. VIX as regressor (HAR-VIX, HAR-D-VIX)
```

Cell 1 of `pipeline.ipynb` does `%run library.ipynb`, which brings every helper function into scope. After that the analysis cells just call those functions directly.

## Folder layout

```
project/
  library.ipynb           # all helper functions: data, vol estimators, HAR, evaluation, strategy, robustness
  pipeline.ipynb          # entry point: %run library.ipynb in cell 1, then runs the 8 analysis sections
  data/
    raw/                  # parquet OHLC per ticker
    processed/            # parquet decomposed returns per ticker
  results/
    tables/               # all CSV/parquet outputs
    figures/              # all PNG plots
  report/
    final_report.tex      # LaTeX source for the final report
    final_report.pdf      # compiled report (15 pages)
  requirements.txt
  README.md
```

The codebase is two notebooks: a **library** with all the helper functions, and a **pipeline** that loads the library and runs the analysis. There are no `.py` source files.

## Tickers and sample

- Indices: SPY, QQQ, IWM
- Stocks: AAPL, JPM
- Volatility reference: ^VIX (Yahoo)
- Risk-free: FRED DGS3MO

Sample: 2000-01-01 through 2026-03-31. In-sample 2000-01 to 2009-12. Walk-forward out-of-sample from 2010-01 onward, with the model refit every 20 trading days on the expanding window.

## Conventions

- Returns are log returns, winsorized at the 1/99 quantiles full-sample (acknowledged minor look-ahead, see report Section 10).
- Variance series are daily (squared log returns or estimator output).
- HAR features use lag 1 (daily), mean of lags 1 to 5 (weekly), 1 to 22 (monthly).
- Primary strategy: long SPY when forecast annualised vol falls below 20%, cash otherwise. 5 bps per one-way trade, daily rebalance, no leverage, no shorting.

## Reproducing the report

```
cd report
pdflatex final_report.tex
pdflatex final_report.tex          # second pass for cross-references
```

Compiled with `texlive/2025`.

## Known caveats

- Yahoo Finance data may drift on re-download; the reported tables use the cached `data/processed/` parquets.
- GARCH(1,1) fitting via the `arch` package can be slow on long series. The cross-estimator section runs all five tickers in roughly 15 to 20 minutes on a typical laptop.
- AAPL threshold strategy degenerates to near-cash because forecast volatility rarely drops below 20%; we report this as a real failure mode in report Section 9.
