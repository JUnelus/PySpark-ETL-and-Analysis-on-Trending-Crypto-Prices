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

![Last Update](https://img.shields.io/badge/last%20update-2026--12--11%2001%3A27%20UTC-blue)

- Pipeline run time: **2026-12-11 01:27 UTC**
- Snapshot date: **2026-12-11**
- Coins tracked: **15**
- Avg daily price change: **-2.25%**

- Top gainer: **LEO (2.31%)**
- Top loser: **HYPE (-5.15%)**

### Trend Charts

![Daily Price Change](artifacts/charts/daily_price_change.png)

![Market Cap Snapshot](artifacts/charts/market_cap_snapshot.png)

### Top Coins Snapshot

| Coin | Symbol | Price | Daily Change | Trend |
|---|---:|---:|---:|---|
| Bitcoin | BTC | $47,173.0000 | -5.05% | Bearish |
| Ethereum | ETH | $1,457.4500 | -2.35% | Bearish |
| Tether | USDT | $0.9995 | -0.05% | Sideways |
| USDC | USDC | $0.9997 | -0.03% | Sideways |
| BNB | BNB | $443.5800 | -1.83% | Bearish |
| XRP | XRP | $0.7828 | -3.15% | Bearish |
| Solana | SOL | $58.4600 | -4.27% | Bearish |
| Figure Heloc | FIGR_HELOC | $1.0020 | -3.65% | Bearish |
| TRON | TRX | $0.2686 | -0.93% | Sideways |
| Hyperliquid | HYPE | $60.0900 | -5.15% | Bearish |

<!-- AUTO-GENERATED-SECTION:END -->
