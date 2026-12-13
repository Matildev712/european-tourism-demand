# European Tourism Demand: Panel Data and SARIMA Forecasting

How do prices, exchange rates and air traffic relate to tourism demand across Europe, and can seasonal models forecast it?
This project analyses monthly overnight stays of non-residents in 15 European countries (2012–2025) and forecasts tourism demand in Austria.

> Longitudinal Models · BSc in Data Science, ISCTE · 2026/27 · Group project (Beatriz Teixeira, Inês Reis, Leonor Neves and Matilde Valadas)
>
> **My contribution:** wrote most of the code: data collection and preparation, panel data models and the SARIMA forecasts.

## Questions
1. Are air passengers, hotel and restaurant prices (HICP) and the real effective exchange rate (REER) associated with tourism demand, after controlling for country differences and common time shocks?
2. Can SARIMA models forecast Austria's two seasonal peaks (winter and summer) better than a Seasonal Naive benchmark?

## Data
- **Eurostat** (monthly, 2012–2025, 15 countries): nights spent by non-residents (`tour_occ_nim`), REER (`ert_eff_ic_m`), HICP for restaurants and hotels (`prc_hicp_midx`) and air passengers (`avia_paoc`).
- **Oxford COVID-19 Government Response Tracker**: Stringency Index, used to model pandemic restrictions.
- Countries: Portugal, Spain, Italy, Greece, Croatia, Cyprus, Malta, France, Austria, Germany, Netherlands, Belgium, Czechia, Poland and Hungary.

## Methods
- **Panel data:** year-on-year log differences; Pooled OLS, fixed effects and random effects, with and without time effects; F tests, Hausman test, Breusch–Pagan; standard errors clustered by country. Balanced panel of 1,800 observations after excluding the pandemic period.
- **Time series (Austria):** Box–Jenkins approach with ADF/KPSS tests, ACF/PACF, AIC and Ljung–Box; SARIMA with pandemic months treated as missing vs. SARIMAX with the Stringency Index; validation on 2024 and test on 2025, compared with a non-seasonal ARIMA and Seasonal Naive using MAE and RMSE.

## Key results
- Air passengers show a positive and significant association with overnight stays: in the country and time fixed effects model, +1% passengers ↔ about +0.55% overnight stays.
- Hotel and restaurant prices show a negative association (−0.48, significant at 5%); the exchange rate is not significant.
- In Austria, **SARIMA(0,1,1)(1,1,1)₁₂** gave the best 2025 forecast: MAE about 22% lower than Seasonal Naive and 64% lower than a non-seasonal ARIMA.

![Austria 2025: observed vs. forecast](figures/fig1_previsao_2025.png)

## Repository structure
```
tourism_analysis.ipynb   full analysis (Part 1: panel data, Part 2: SARIMA)
data/                    Eurostat and OxCGRT extracts used in the notebook
figures/                 exploratory plots, diagnostics and forecasts
report/relatorio.pdf     final report (Portuguese)
```

## Tech stack
Python · pandas · statsmodels · scikit-learn · SciPy · matplotlib
