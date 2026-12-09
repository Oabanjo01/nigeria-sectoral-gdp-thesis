# Drivers of Economic Growth in Nigeria

**A comparative analysis of sectoral GDP contributions, 1990Q1 to 2024Q4**

MSc Data Science Management capstone project, Rome Business School.

This repository contains the final analysis notebook for a study of how six sectors of the Nigerian economy (agriculture, trade, oil and gas, manufacturing, energy, and ICT) relate to real GDP over 35 years of quarterly data. It combines econometric time-series methods (ARDL cointegration) with machine learning (regularised regression, tree ensembles, and SHAP attribution) and compares what each approach says about which sectors drive growth.

## The question

Nigeria's growth has long been discussed in terms of oil dependence. The study asks whether, and how, that dependence has changed:

1. How have the six sectors evolved in size and share since 1990?
2. Do sectoral output and the macroeconomic controls share a long-run relationship with GDP, and how quickly does GDP return to that relationship after a shock?
3. Can sectoral growth rates forecast GDP growth better than simple naive rules?
4. Which sectors matter most, and do econometric and machine learning rankings agree?

## Data

A quarterly master dataset of 140 observations (1990Q1 to 2024Q4) built from NBS sectoral GDP (via the CBN Real GDP tables) and CBN series for three macroeconomic controls: the monetary policy rate, broad money supply (M2), and the official exchange rate.

Quarterly sectoral GDP for Nigeria was not published before 2010. Of the 140 GDP quarters, **60 are published observations (2010Q1 to 2024Q4) and 80 are temporally benchmarked** from published annual totals. A `GDP_OBSERVED` flag marks each row, and every test and model is run on both the full sample and the published-only sample so that results can be checked for sensitivity to the benchmarked history.

The dataset is included in [`data/`](data/), with a description of every variable, its provenance and sources in [`data/README.md`](data/README.md).

## Methods

| Stage | Approach |
|---|---|
| Descriptive analysis | Summary statistics, coefficients of variation, sector share trends |
| Stationarity | ADF, KPSS and Phillips-Perron on seasonally adjusted logs; Zivot-Andrews for structural breaks |
| Long-run relationship | ARDL bounds test (case 3) and Johansen trace test |
| Short-run dynamics | ARDL with AIC lag selection (max 4 quarters) and an error-correction model |
| Diagnostics | Durbin-Watson, Ljung-Box, Breusch-Godfrey, Jarque-Bera, Breusch-Pagan |
| Forecasting | Ridge, Lasso, ElasticNet, Random Forest and XGBoost in leak-free scikit-learn pipelines, evaluated by walk-forward validation against two naive baselines |
| Attribution | Bootstrapped permutation importance (200 resamples) and SHAP |

## Key results

All figures below are produced by the notebook.

- **Long-run relationship.** The ARDL bounds test rejects no cointegration (F = 3.86, upper-bound p = 0.010). The error-correction coefficient is -0.174, so roughly 17% of any deviation from the long-run path is closed each quarter.
- **Long-run elasticities.** Agriculture (0.385), manufacturing (0.199) and trade (0.191) carry the largest long-run coefficients; oil and gas is small (0.033).
- **Forecasting.** Trained on published quarters only, Lasso achieves a mean RMSE of 1.10 percentage points on real GDP growth across four walk-forward test windows, against 2.24 for a historical-mean baseline and 1.61 for a persistence baseline. Training the linear models on the longer, mostly benchmarked history made them worse, while Random Forest moved the other way.
- **Sector importance.** In short-run growth, trade and manufacturing dominate both the bootstrapped importance and SHAP rankings. Their bootstrap intervals overlap, so the data cannot separate the two, but both rank clearly above every other feature.
- **Two lenses, two rankings.** ARDL ranks agriculture first because it captures structural size relationships in levels. SHAP ranks it last because it captures short-run growth momentum, and agriculture is large but stable. The divergence is expected from the methods rather than a contradiction.

### Limitations

- 80 of 140 GDP quarters are benchmarked rather than measured, which smooths the pre-2010 series and can bias unit-root tests towards non-rejection.
- ARDL residuals show heteroskedasticity (Breusch-Pagan p = 0.014) and non-normality (Jarque-Bera p = 0.003); HAC standard errors are recommended for inference.
- Walk-forward test windows are short (8 quarters), so R² is unstable and RMSE is used as the primary metric.
- Findings describe associations; they do not establish causal effects of sectoral output on GDP.

## Repository structure

```
.
├── notebooks/
│   └── nigeria_sectoral_gdp_analysis.ipynb   # full analysis, with saved outputs
├── data/
│   ├── Nigeria_Master_Dataset_QUARTERLY_1990Q1_2024Q4.xlsx
│   └── README.md                             # variables, provenance and sources
├── outputs/                                  # tables and figures written here on local runs
├── requirements.txt
└── README.md
```

## Running the notebook

**Locally:**

```bash
git clone https://github.com/Oabanjo01/nigeria-sectoral-gdp-thesis.git
cd nigeria-sectoral-gdp-thesis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/nigeria_sectoral_gdp_analysis.ipynb
```

The notebook finds the dataset in `data/` automatically and writes its tables (`Table_*.csv`) and figures (`fig_*.png`) to `outputs/`. A full run takes a few minutes, most of it the 200-resample bootstrap.

**In Google Colab:** open the notebook in Colab. It installs its own dependencies and asks you to upload the dataset from `data/` if it cannot find it on Google Drive.

The saved outputs in the notebook come from a clean run of this repository, and the headline results above reproduce exactly. Bootstrap intervals can differ in the fourth decimal place across library versions.

## Team and acknowledgement

Developed by Group 4 (Cattanzo Group), a five-member team, as the capstone project for the MSc in Data Science Management at Rome Business School. Repository maintained by Olabanjo Olakunori.
