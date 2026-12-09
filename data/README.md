# Data

`Nigeria_Master_Dataset_QUARTERLY_1990Q1_2024Q4.xlsx` is the quarterly master dataset used by the notebook: 140 quarters (1990Q1 to 2024Q4) of real GDP, six sectors and three macroeconomic controls.

| Sheet | Contents | Rows |
|---|---|---|
| `README` | Scope, provenance, benchmarking method, variable map and source notes | |
| `Levels_Q` | Levels as published or benchmarked (the literal splice) | 140 |
| `Levels_Q_SA` | Seasonally adjusted levels; used for all modelling in levels or logs | 140 |
| `Log_Levels_Q` | Natural logs of the seasonally adjusted levels | 140 |
| `Growth_Rates_Q` | Year-on-year growth rates | 136 |
| `Seasonal_Factors` | Multiplicative seasonal factors estimated from the published 2010Q1 to 2024Q4 quarters | |

## Variables

| Column | Description | Unit |
|---|---|---|
| `GDP` | Real GDP at basic prices (dependent variable) | NGN billion, 2019 prices |
| `AGR` | Agriculture: crops, livestock, forestry, fishing | NGN billion |
| `TRD` | Trade: wholesale and retail | NGN billion |
| `OIL` | Crude petroleum and natural gas | NGN billion |
| `MFG` | Manufacturing | NGN billion |
| `ENG` | Electricity, gas, steam and air conditioning supply | NGN billion |
| `ICT` | Information and communication (broad definition) | NGN billion |
| `POLICY_RATE` | Monetary policy rate (MRR before December 2006, MPR after), quarterly average | % per year |
| `M2` | Broad money supply, end of quarter | NGN billion |
| `EXG` | Official NGN/USD exchange rate, quarterly average | NGN per USD |
| `REGIME_SHIFT` | 1 from 2007Q1 (introduction of the MPR corridor), 0 before | dummy |

## Provenance

The `*_OBSERVED` flags in `Levels_Q` mark each value as a published observation (1) or a benchmarked or estimated value (0).

| Series | Published quarters | Estimated span |
|---|---|---|
| GDP and the six sectors | 60 of 140 | 1990Q1 to 2009Q4 |
| Policy rate | 140 of 140 | none |
| M2 | 128 of 140 | 1990Q1 to 1992Q4 |
| Exchange rate | 136 of 140 | 1990Q1 to 1990Q4 |

Quarterly sectoral GDP for Nigeria was not compiled before 2010. The 1990 to 2009 GDP quarters are temporally disaggregated from published annual totals using proportional Denton-type benchmarking on the log scale, so the four quarters of every year sum exactly to the published annual figure. The `README` sheet inside the workbook documents the method and its limitations in full.

## Sources

- Sectoral and total real GDP: National Bureau of Statistics (2019 base, 2025 rebasing), via the Central Bank of Nigeria Real GDP tables
- Monetary policy rate, broad money (M2) and official exchange rate: Central Bank of Nigeria statistical database (monthly series, aggregated to quarters)
