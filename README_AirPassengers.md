# Air Passengers Time Series Forecasting

## Overview
This notebook performs time series analysis and forecasting on the classic **AirPassengers dataset**, which tracks monthly airline passenger counts. It uses ARIMA modeling to predict future passenger numbers 24 months ahead.

---

## Dataset
- **File:** `AirPassengers.csv`
- **Columns:** `Month`, `#Passengers`
- **Frequency:** Monthly

---

## Requirements
```
pandas
matplotlib
statsmodels
pmdarima
```

---

## Workflow

1. **Load & Parse Data** — Reads the CSV and converts the `Month` column to datetime, setting it as the index.
2. **Stationarity Test** — Runs the Augmented Dickey-Fuller (ADF) test to determine if the series is stationary (p-value ≤ 0.05 = stationary).
3. **Model Selection** — Uses `auto_arima` to automatically identify the best ARIMA(p, d, q) order.
4. **Model Fitting** — Fits a `statsmodels` ARIMA model using the selected order.
5. **Forecasting** — Generates a **24-month forecast** beyond the last observed data point.
6. **Visualization** — Plots the original time series and forecast on a single chart.

---

## Output
A line chart displaying:
- **Blue line** — Historical passenger counts
- **Red line** — 24-month forecasted values

---

## How to Run
1. Place `AirPassengers.csv` in the same directory as the notebook.
2. Install dependencies:
   ```bash
   pip install pandas matplotlib statsmodels pmdarima
   ```
3. Open and run all cells in `pass.ipynb`.
