# Data Collection and Loading Batches

[한국어](README.md) · **English**

The Python scripts in `jobs/` and Spring's schedulers and sync services are separate execution paths. The Python batches do not start automatically with FastAPI.

| Job file | Responsibility |
|---|---|
| `bootstrap_stock_from_kis.py` | Basic stock information from KIS |
| `load_price_ohlcv.py` | Korean price OHLCV backfill and refresh |
| `load_index_ohlcv.py` | Industry index time series |
| `load_stock_investor_flow.py`, `load_market_investor_flow.py` | Investor flows by stock and by market |
| `import_financials.py`, `import_short_selling.py` | Financial statement and short selling import |
| `apply_stock_industry_manual_mapping.py` | Manual industry classification mapping |
| `kis_overseas_industry_codes.py`, `kis_overseas_daily_chartprice.py` | Tools to look up and save overseas industry codes and charts |
| `kis_raw_lookup.py` | Tool for inspecting raw KIS responses |

Check each script's `parse_args`, environment variable names, and `main` before running it. Depending on the script, it may connect to MySQL, call external APIs, or write files. Provide credentials through local configuration and never put them in documents.

For operating principles, see the [ETL policy (Korean)](../policy/ETL_POLICY.md).
