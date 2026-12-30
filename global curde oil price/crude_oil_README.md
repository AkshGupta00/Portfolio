# Crude Oil Price Analysis and Forecasting

Monthly crude oil prices from 1970 to 2026: long-term trend, volatility and a forecast tested against a naive baseline.

## Data
`fuel_prices_1970_2026.csv` with columns `Date` and `Crude_Oil_Price` (USD, monthly).

Source and benchmark: _add the link and the benchmark name (Brent, WTI or average)_

## Method
1. Data quality checks
2. Trend with a 12-month moving average and major events
3. Yearly averages
4. Month-on-month returns and 12-month rolling volatility
5. Prophet compared with a naive forecast on the last 24 months
6. 24-month forecast

## Results (last 24 months held out)
| Method | MAE (USD) | MAPE |
|---|---|---|
| Naive (last price) | 14.23 | 22.0% |
| Prophet | 6.84 | 9.1% |

This is a single test window. Prophet missed the price jump in March 2026.

## How to run
Put the CSV next to the notebook, install pandas, matplotlib and prophet, then run all cells.

## Limitations
Price data only, one test window, no inflation adjustment.
