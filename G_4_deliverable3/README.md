# Time Series Analysis and Forecasting - easyJet Flight Delays at London Gatwick Airport

Group project for the course **Time Series and Forecasting** (2026/2027)

**Group 4:** Joana Ferreira (up202305202), Leonor Baía (up202304808), Mariana Bissacot (up202306832), Rita Nunes (up202305232)

## Research question

> Can we forecast the monthly average departure delay of easyJet flights at London Gatwick Airport?

The target is the flight-weighted average departure delay (minutes) of scheduled easyJet departures from Gatwick, computed monthly from January 2001 to July 2026 (307 months).

## Data

UK Civil Aviation Authority (CAA), UK Flight Punctuality Statistics, monthly "Full Analysis Arrival/Departure" files.

The analysis uses data up to **July 2026**. August and September 2026 are held out from estimation and used only to check the final forecast.

## Repository structure

```
G_4_deliverable3/
├── easyJet_Gatwick_Deliverable3.ipynb       # full analysis (Parts I–III)
├── datasets_iniciais/                       # raw monthly CAA files
├── dados_consolidados/                      # consolidated and monthly series 
├── resultados_d2/                           # tables from Part II 
├── resultados_d3/                           # tables from Part III 
├── easyJet_Gatwick_Final_presentation.pdf   # presentation slides
├── requirements.txt
└── README.md
```

## Notebook contents

| Part | Sections | Content                                                    |
| ---- | -------- | ---------------------------------------------------------- |
| I    | 1–12    | Data preparation and exploratory analysis                  |
| II   | 13–25   | Selection of candidate models (Box-Jenkins cycle)          |
| III  | 26–43   | Forecast evaluation, model selection and 12-month forecast |

## How to reproduce

1. Install Python 3.11 (or later) and the packages:
   ```
   pip install -r requirements.txt
   ```
2. Open `easyJet_Gatwick_Deliverable3.ipynb` from this folder and run all cells in order.

The notebook builds `dados_consolidados/` from the raw files in `datasets_iniciais/`. If the raw folder is not present, it uses the existing consolidated file instead. The folders `resultados_d2/` and `resultados_d3/` are recreated on each run.

## Main result

The selected model is a **SARIMA(2,0,0)(0,1,1)₁₂ on the square-root scale**, with a COVID-19 step dummy (March 2020 – December 2021) and a June 2020 pulse.

Over 384 out-of-sample forecasts it has a mean absolute error of 4.83 minutes, against 5.06 for the seasonal naïve benchmark. It is clearly better one month ahead, and its prediction intervals are well calibrated.
