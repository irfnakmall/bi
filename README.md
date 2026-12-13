# Favorita Retail Intelligence

Business Intelligence project for Corporación Favorita store-sales data (Ecuador).

## Project deliverables

The project explores two dashboard views:

1. **Business Overview** — sales KPIs, historical trend, province/store comparisons, weekday patterns and category filters.
2. **Analytics & Insights** — sales-change decomposition, store-level shifts, daily patterns and forecasting model evaluation.

## Data source

The primary public dataset is the [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data) dataset. It contains daily unit sales for Favorita stores and product families in Ecuador, with supporting store, transaction, holiday and oil-price tables.

The available training period is **2013-01-01 through 2017-08-15**. Therefore, 2017 is a partial year; it must not be described as a complete calendar year.

## Reproducibility

- Python notebook: see `notebooks/`.
- Processed tables and data dictionary: see `data/`.
- Dashboard source and static build: see `dashboard/`.
- Python dependencies: `requirements.txt`.

Download the original competition files from Kaggle and place the required CSV files in `data/raw/` before running preprocessing. Do not commit large raw files unless using Git LFS and checking GitHub's file-size limits.

## Important metric notes

- `sales` is unit quantity, not revenue; the dataset does not provide product selling prices.
- Transaction counts are store-level and should not be presented as category-specific transactions.
- Store/province comparisons should distinguish total volume from per-store averages.
- Forecast metrics must identify their test window and aggregation level.

## License and attribution

Dataset access and usage are governed by the source repository/competition terms. Cite Kaggle's Store Sales - Time Series Forecasting dataset in project presentations and reports.
