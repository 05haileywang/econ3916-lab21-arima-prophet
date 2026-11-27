# econ3916-lab21-arima-prophet

# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective

The goal of this lab was to compare the forecasting performance of ARIMA and Prophet using U.S. CPI data and determine whether ARIMA improves upon a naive forecast.

## Methodology

- I pulled monthly, seasonally adjusted U.S. CPI data (CPIAUCSL) from FRED from January 1990 to July 2026.
- I filled the missing observation in October 2025 using time interpolation and took the natural log of CPI.
- I used ACF and PACF plots to examine autocorrelation and identify potential ARIMA orders.
- I held out the last 24 months as the test set and used `auto_arima` to select the model order.
- I used the Ljung-Box test to determine whether significant autocorrelation remained in the residuals.
- I fitted Prophet using the same training data and compared both models using Mean Absolute Scaled Error (MASE).
- I wrote an `expanding_mae()` function to refit ARIMA before each test month and compare its one-month-ahead forecasts with the naive forecast.
- I also applied ARIMA and Prophet to the U.S. unemployment rate to examine how the models perform on a different time series.

## Key Findings

- The selected model was ARIMA(0,1,2), with an AIC of -3821.21.
- The Ljung-Box test produced p-values of 0.580278, 0.003352, 0.001321, and 0.002197 at lags 6, 12, 18, and 24, respectively. This showed that significant autocorrelation remained in the residuals.
- ARIMA had a MASE of 1.2564, compared to Prophet's MASE of 1.9529. ARIMA performed better, but both models had a MASE greater than 1.
- The original MASE comparison used different forecasting horizons for the model forecasts and the naive baseline.
- When both ARIMA and the naive forecast predicted one month ahead, ARIMA had an MAE of 0.00140 compared to the naive forecast's MAE of 0.00283. This showed that ARIMA improved upon the naive forecast when both used the same forecasting horizon.
- For the unemployment rate, automatic model selection chose ARIMA(0,1,0) without an intercept. ARIMA had a MASE of 0.6643 compared to Prophet's MASE of 5.3815. The selected ARIMA model was equivalent to a naive forecast.
