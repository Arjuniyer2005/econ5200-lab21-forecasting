# econ5200-lab21-forecasting
# Forecasting CPI and Market Volatility

## Objective

I examined how model specification, seasonality, and volatility affect time series forecasts.

## Methodology

- Analyzed U.S. CPI data from FRED (2000–June 2026).
- Diagnosed and corrected an ARIMA forecasting pipeline.
- Used the ADF test to determine the appropriate differencing order.
- Added seasonal terms to account for monthly CPI patterns.
- Applied the Ljung-Box test to examine residual autocorrelation.
- Fitted a GARCH(1,1) model to daily S&P 500 returns from 2000 to 2024.
- Implemented an expanding-window backtest in `src/forecast_evaluation.py`.

## Key Findings

- The original ARIMA model incorrectly treated non-stationary CPI as stationary, failed to account for seasonality, and included initialization residuals in its diagnostic tests.
- Correcting these errors improved the forecast, although the repaired SARIMA model still showed residual autocorrelation, with Ljung-Box p-values of 0.0144 and 0.0183.
- The GARCH model estimated a volatility-shock half-life of 39.5 trading days.
- Across eleven forecast origins, SARIMA achieved the lowest mean MASE of 0.4719, followed by ARIMA at 0.6178 and seasonal naive at 1.6324.

## Conclusion

I found that correcting model specification and accounting for seasonality can substantially improve forecasting accuracy. I also learned that evaluating forecasts across multiple periods is more reliable than judging performance on a single year.
