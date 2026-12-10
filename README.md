# Retail Demand Forecasting

A product-level demand forecasting project for the 7Learnings Data Science case study.

## Objective

Forecast daily `sales_before_returns` for **3,920 products** in the German market (`DE`, `myshop.de`) from **7 to 20 September 2026**, using only data available up to **6 September 2026**.

## Key results

| Topic | Result |
|---|---|
| Data cleaning | Removed 98 placeholder rows (10000 / 99999 units, 5.3M fake units), 482 negative quantities and 25 rows dated 1970. |
| Model | XGBoost, trained on the last 365 days. It forecasts 14 days ahead recursively and only uses information known on the forecast day. |
| Historical test (24 Aug – 6 Sep) | XGBoost WAPE **21.9%** vs 22.3% (Ridge) and 24.9% (seasonal baseline). Bias +4.5%. |
| Final forecast | **13,472 units per day**, 9% below the last week before the cutoff. |
| Planner question (Focus × Tops) | The drop is real (−7.1%) and mostly the normal end-of-summer decline. **Recommendation: plan ~1,050 units**, about 7% below the model forecast. |

## Project structure

```
retail-demand-forecasting/
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   └── 02_model_development.ipynb
├── reports/
│   ├── 03_merchandise_planner_investigation.ipynb
│   └── merchandise_memo.md
├── predictions/
│   └── predictions.csv
├── data/                  # local only, not in this repository
│   ├── raw/               # 7ldata.duckdb, sample_prediction.csv
│   └── outputs/           # files created by notebooks 02 and 03
├── environment.yml
└── README.md
```

## What each file contains

| File | What it answers | Main contents |
|---|---|---|
| `notebooks/01_exploratory_data_analysis.ipynb` | What does the data look like, and what must be cleaned? | Data inventory, cleaning rules, demand patterns (weekday, trend, concentration), catalog, traffic, stock and promotions, and the decisions passed on to modelling. |
| `notebooks/02_model_development.ipynb` | How good is the forecast, and why? | Daily panel, features, baseline vs Ridge vs XGBoost on a 14-day historical test, the final forecast, the promotion assumption test, forecast drivers (SHAP), and saving the outputs. |
| `reports/03_merchandise_planner_investigation.ipynb` | Should we cut the forecast for Focus articles × Tops? | Checks the drop and how it changes with cleaning, tests five explanations (demand shape, traffic, stock, promotions, seasonality), compares two forecast adjustments on 15 past forecast dates, and gives a recommendation with the cost of being wrong. |
| `reports/merchandise_memo.md` | What should the planner do? | Five-bullet memo (under 300 words). Every number links back to a section of notebook 03. |
| `predictions/predictions.csv` | The case deliverable | `product_id`, `date`, `predicted_sales`. 54,880 rows (3,920 products × 14 days), same order as `sample_prediction.csv`. Created by notebook 02. |

Each notebook starts with an executive summary. Each section ends with two short blocks: **What we found** (technical result) and **Business impact** (what it means for the business).

## Where to start

- **Short on time:** read `reports/merchandise_memo.md` and the executive summary at the top of each notebook.
- **Full review:** read the notebooks in order: 01 → 02 → 03.

## Setup

1. Create and activate the environment:

```bash
conda env create -f environment.yml
conda activate retail-forecast
```

2. Put the case data in `data/raw/`:

```
data/raw/7ldata.duckdb
data/raw/sample_prediction.csv
```

The case data is not in this repository. `data/` is excluded in `.gitignore`.

3. Run the notebooks in order (01 → 02 → 03). Notebook 03 reads files created by notebook 02, so run 02 first.

**Run times** (2 CPUs, 7 GB RAM): notebook 01 takes ~30 s, notebook 02 ~2 min (peak memory ~4 GB) and notebook 03 a few seconds.

## Generated outputs

Notebook 02 writes the case deliverable to `predictions/`. It also writes files for a future demo app to `data/outputs/`; these are local only and not pushed.

| File | Contents |
|---|---|
| `predictions/predictions.csv` | Final forecast (XGBoost), 7–20 Sep 2026. |
| `data/outputs/forecasts.csv` | Final forecast from all three models (baseline, Ridge, XGBoost). |
| `data/outputs/prediction_errors.csv` | Historical test: forecast, actual and error per product, day and model. |
| `data/outputs/model_metrics.csv` | WAPE, MAE, RMSE and bias per model: overall, by forecast day, by item role and for the planner cohort. |
| `data/outputs/feature_importance.csv` | What pushes each product's forecast up or down (per product and model). |
| `data/outputs/feature_importance_global.csv` | Overall importance of each feature. |
| `data/outputs/sales_history.csv` | The last 8 weeks of sales and clicks per product, to plot next to the forecast. |
| `data/outputs/products.csv` | Product attributes, with a flag for the planner cohort. |
| `data/outputs/anomaly_flags.csv` | Rows removed by cleaning (placeholder quantities, negative quantities, 1970 dates). |
| `data/outputs/memo_key_figures.csv` | Every number used in the memo (created by notebook 03). |
| `data/outputs/fig_cohort_investigation.png` | The compact chart from notebook 03. |

## Main assumptions and limitations

- **No look-ahead.** Every query stops at 6 September 23:59. The database contains actual sales for 7–20 September; we never use them.
- **Promotions.** The 10% voucher has only 6 days of history and has no untreated group. The forecast assumes **no extra uplift** from vouchers (tested in notebook 02, section 8.1).
- **One test window.** Model comparison is based on a single 14-day historical window.
- **One past year.** The seasonal pattern in notebook 03 is based on a single previous summer.
- **Cost assumptions.** The memo assumes a missed sale costs the profit per unit, and an unsold unit costs a 30% markdown.

## AI usage declaration

AI tools were allowed for this case study. This is how they were used.

**Tool used:** Claude (Anthropic), as a chat assistant.

It helped on restructuring and presentation, code review and debugging, checking number, extending the analysis, and writing.

The analysis plan, cleaning rules and the definition of the cohort, model choice, notebooks and the seasonality hypothesis and all final decisions is my own work. I reviewed all AI-suggested code and text before including it. 