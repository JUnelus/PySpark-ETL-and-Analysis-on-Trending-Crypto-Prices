# PySpark-ETL-and-Analysis-on-Trending-Crypto-Prices

Daily ETL and trend analysis project for top cryptocurrencies using Python, PySpark, and GitHub Actions.

## What this project does

- Pulls the latest top crypto market data from CoinGecko.
- Stores both the latest snapshot and a daily history CSV.
- Runs a PySpark ETL job to compute day-over-day trend metrics.
- Generates daily charts and a trend summary report.
- Auto-updates this `README.md` and commits changes from GitHub Actions on a schedule.

## Project structure

- `fetch_crypto_data.py`: Download and persist the latest and historical data.
- `pyspark_etl.py`: Compute trend metrics in PySpark.
- `analysis/exploratory_analysis.py`: Build charts and daily summary artifacts.
- `update_readme.py`: Inject latest metrics/charts/table into the README.
- `pipeline.py`: Orchestrate all steps end-to-end.
- `.github/workflows/daily_pipeline.yml`: Daily automated run and commit.

## Quick start (local)

```bash
python -m pip install -r requirements.txt
python pipeline.py
```

If you already have data and only want to re-run ETL/analysis:

```bash
python pipeline.py --skip-fetch
```

## Automated daily updates (GitHub Actions)

The workflow runs daily and can also be triggered manually.
It updates:

- `data/crypto_prices.csv`
- `data/crypto_prices_history.csv`
- `output/trends_report.csv`
- `output/latest_trends.csv`
- `artifacts/charts/*.png`
- `artifacts/reports/daily_summary.*`
- `README.md`

<!-- AUTO-GENERATED-SECTION:START -->
## Latest Automated Update

![Last Update](https://img.shields.io/badge/last%20update-2026--12--21%2001%3A25%20UTC-blue)

- Pipeline run time: **2026-12-21 01:25 UTC**
- Snapshot date: **2026-12-21**
- Coins tracked: **15**
- Avg daily price change: **-1.47%**

- Top gainer: **FIGR_HELOC (0.94%)**
- Top loser: **DOGE (-3.81%)**

### Trend Charts

![Daily Price Change](artifacts/charts/daily_price_change.png)

![Market Cap Snapshot](artifacts/charts/market_cap_snapshot.png)

### Top Coins Snapshot

| Coin | Symbol | Price | Daily Change | Trend |
|---|---:|---:|---:|---|
| Bitcoin | BTC | $45,829.0000 | -2.40% | Bearish |
| Ethereum | ETH | $1,513.8900 | -3.11% | Bearish |
| Tether | USDT | $0.9996 | 0.02% | Sideways |
| USDC | USDC | $0.9998 | 0.01% | Sideways |
| BNB | BNB | $446.1100 | -1.44% | Bearish |
| XRP | XRP | $0.7672 | -2.80% | Bearish |
| Solana | SOL | $58.6200 | -2.56% | Bearish |
| Figure Heloc | FIGR_HELOC | $1.0750 | 0.94% | Sideways |
| TRON | TRX | $0.2794 | -1.26% | Bearish |
| Hyperliquid | HYPE | $66.3000 | -0.66% | Sideways |

<!-- AUTO-GENERATED-SECTION:END -->
