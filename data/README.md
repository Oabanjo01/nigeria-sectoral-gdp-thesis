# Data

The notebook expects one file in this folder:

```
Nigeria_Master_Dataset_QUARTERLY_1990Q1_2024Q4.xlsx
```

It must contain four sheets:

| Sheet | Contents | Rows |
|---|---|---|
| `Levels_Q` | Real GDP, six sectors and three controls, as published or benchmarked | 140 |
| `Levels_Q_SA` | Seasonally adjusted levels | 140 |
| `Log_Levels_Q` | Logs of the seasonally adjusted levels | 140 |
| `Growth_Rates_Q` | Year-on-year growth rates | 136 |

`Levels_Q` also carries the provenance flags `GDP_OBSERVED`, `POLICY_RATE_OBSERVED`, `M2_OBSERVED` and `EXG_OBSERVED` (1 = published, 0 = benchmarked or estimated).

## Sources

- Sectoral and total real GDP: National Bureau of Statistics, via the Central Bank of Nigeria Real GDP tables
- Monetary policy rate, broad money (M2) and official exchange rate: Central Bank of Nigeria statistical database

The dataset is not committed to this repository. Contact the maintainer for access.
