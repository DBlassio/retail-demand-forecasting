# Retail Demand Forecasting

A product-level demand forecasting project developed as part of the 7Learnings Data Science case study.

## Objective

Build a forecasting approach to predict daily product sales for the German market (`DE`, `myshop.de`).

The task is to forecast `sales_before_returns` for 3,920 products over the 14-day period from September 7 to September 20, 2026, using historical data available up to September 6, 2026.

## Approach

The project follows an end-to-end workflow:

- **Exploratory data analysis:** Understand sales patterns, data quality, and product-level differences.
- **Feature engineering:** Build historical demand features and prepare the data for forecasting.
- **Forecasting models:** Develop and compare a baseline model with a machine learning approach.
- **Model evaluation:** Use time-based backtesting to compare forecast accuracy and identify limitations.
- **Business analysis:** Investigate recent sales changes, traffic, stock, promotions, and seasonality.
- **Recommendations:** Translate the findings into practical commercial insights.

## Project Structure

- `notebooks/`: Exploratory analysis, model development, and business investigation.
- `src/`: Reusable data processing, feature engineering, modeling, and evaluation code.
- `sql/`: SQL queries for data extraction and business analysis.
- `reports/`: Key findings and business recommendations.
- `tests/`: Basic tests.
- `data/`: Local input data and generated outputs. **Not included in this public repository.**

## Where to Start

For a quick overview, I recommend reviewing the notebooks in this order:

1. **Exploratory Data Analysis:** Data quality, sales patterns, and initial findings.
2. **Model Development:** Forecasting approach, validation results, and final predictions.
3. **Merchandise Planner Investigation:** Commercial analysis of the selected product cohort and implications for the forecast.

## Setup

Create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate retail-forecast
```

The original case-study datasets are not included in this repository. They are excluded through `.gitignore` and must be placed in the local `data/` directory before running the notebooks.

## Outputs

The forecasting workflow produces:

- `forecasts.csv`: Daily predictions for each product.
- `prediction_errors.csv`: Historical backtesting errors.
- `feature_importance.csv`: Main drivers used by the forecasting model.
- `anomaly_flags.csv`: Observations flagged for further review.

The goal is not only to generate accurate forecasts, but also to understand the business context behind demand changes and communicate the limitations and risks of the recommendations.