# Forecast & MCDM BI Dashboard

Interactive web dashboard for time-series forecasting comparison and multi-criteria decision analysis (MCDM) using monthly international tourist arrival data at Soekarno-Hatta International Airport (2008-2019, BPS).

## Features
- **Time-Series Forecasting**: Interactive 2008-2019 historical series (132 train / 12 chronological 2019 test-set months), toggleable 2019 test-set forecast comparison (SARIMA with 95% confidence interval, Holt-Winters multiplicative, Holt-Winters additive, WMA, STL + ARIMA, ARIMA, LSTM), and MAE/RMSE/MAPE evaluation table.
- **MCDM Decision Simulator**: Interactive AHP weight sliders and +-20% sensitivity presets (10 scenarios) recomputing TOPSIS closeness scores, PROMETHEE II net flows (Type V linear thresholds), Spearman rank correlation, baseline verdict KPIs, and operational risk notes live in the browser.

## Project Structure
- `index.html` - Dashboard markup, forecast datasets, and browser-side MCDM calculation logic.
- `styles.css` - Responsive layout and WCAG AA high-contrast styling.
- `README.md` - Project documentation.