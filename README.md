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

![Last Update](https://img.shields.io/badge/last%20update-2026--12--24%2001%3A20%20UTC-blue)

- Pipeline run time: **2026-12-24 01:20 UTC**
- Snapshot date: **2026-12-24**
- Coins tracked: **15**
- Avg daily price change: **-0.47%**

- Top gainer: **HYPE (1.4%)**
- Top loser: **ZEC (-6.87%)**

### Trend Charts

![Daily Price Change](artifacts/charts/daily_price_change.png)

![Market Cap Snapshot](artifacts/charts/market_cap_snapshot.png)

### Top Coins Snapshot

| Coin | Symbol | Price | Daily Change | Trend |
|---|---:|---:|---:|---|
| Bitcoin | BTC | $47,143.0000 | -0.49% | Sideways |
| Ethereum | ETH | $1,528.9900 | 0.37% | Sideways |
| Tether | USDT | $0.9992 | 0.02% | Sideways |
| USDC | USDC | $0.9997 | 0.02% | Sideways |
| BNB | BNB | $453.3900 | -0.43% | Sideways |
| XRP | XRP | $0.7749 | 0.62% | Sideways |
| Solana | SOL | $59.0700 | -0.12% | Sideways |
| Figure Heloc | FIGR_HELOC | $1.0260 | -0.77% | Sideways |
| TRON | TRX | $0.2845 | 0.40% | Sideways |
| Hyperliquid | HYPE | $68.1800 | 1.40% | Bullish |

<!-- AUTO-GENERATED-SECTION:END -->
