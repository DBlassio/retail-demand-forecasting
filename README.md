# Retail Demand Forecasting

A daily product-level retail demand forecasting project.

## Objective

Develop a forecasting approach to predict daily unit sales at product level.

The project covers:

- Exploratory data analysis and data quality checks.
- Feature engineering and historical demand analysis.
- Baseline and machine learning forecasting models.
- Time-based validation and forecast evaluation.
- Commercial investigation of changes in product demand.
- A lightweight API demo for forecast exploration.

## Project Structure

- `notebooks/`: Exploratory analysis and experiments.
- `src/`: Reusable data, feature engineering, modeling and evaluation code.
- `sql/`: Analytical SQL queries.
- `reports/`: Findings and business recommendations.
- `tests/`: Basic tests.

## Setup

Create the Conda environment:

```bash
conda env create -f environment.yml
conda activate retail-forecast