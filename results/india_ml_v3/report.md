# Experiment report: india_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20270102T081553Z-e8bce3` · commit `e77442a` · data `4134e5a09fb9`
- Out-of-sample window: 2014-01-11 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital Rs 44,000, kill switch at Rs 22000 loss, whole shares, costs: india model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1424 | 0.148 | 0.974 | -0.3633 | -0.2875 | 0.09 | 0.0002 | 0.0 | 0.439 | None | 183546.0 | None |
| stable_only | 0.1336 | 0.1312 | 1.022 | -0.215 | -0.1462 | 5.7 | 0.0242 | -0.0088 | 0.5 | 0.0 | 168951.2 | None |
| active_only | 0.1616 | 0.219 | 0.794 | -0.4947 | -0.4557 | 14.97 | 0.1174 | 0.0192 | 0.232 | 0.003 | 219524.8 | None |
| blend_fixed_90 | 0.1249 | 0.1268 | 0.992 | -0.2475 | -0.152 | 6.67 | 0.0465 | -0.0175 | 0.461 | 0.0 | 155562.0 | None |
| blend_fixed_80 | 0.127 | 0.1269 | 1.006 | -0.2795 | -0.165 | 7.81 | 0.057 | -0.0154 | 0.48 | 0.0 | 158716.8 | None |
| blend_fixed_70 | 0.1284 | 0.1308 | 0.989 | -0.3092 | -0.2075 | 9.02 | 0.0664 | -0.014 | 0.458 | 0.0 | 160780.4 | None |
| blend_fixed_60 | 0.1307 | 0.1372 | 0.964 | -0.3395 | -0.2497 | 10.02 | 0.0742 | -0.0117 | 0.426 | 0.0 | 164366.4 | None |
| blend_fixed_50 | 0.1312 | 0.1468 | 0.913 | -0.3692 | -0.29 | 11.06 | 0.0815 | -0.0112 | 0.364 | 0.0 | 165118.8 | None |
| blend_vol_target | 0.1262 | 0.1363 | 0.941 | -0.3395 | -0.2497 | 9.99 | 0.0732 | -0.0162 | 0.398 | 0.0 | 157572.8 | None |
| blend_drawdown_throttle | 0.1276 | 0.1291 | 0.995 | -0.2709 | -0.163 | 8.87 | 0.065 | -0.0148 | 0.465 | 0.0 | 159693.6 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2009-01-11..2014-01-11 | 2014-01-11..2015-01-11 | `{'top_n': 2}` | 0.953 |
| 2010-01-11..2015-01-11 | 2015-01-11..2016-01-11 | `{'top_n': 3}` | 1.357 |
| 2011-01-11..2016-01-11 | 2016-01-11..2017-01-11 | `{'top_n': 3}` | 1.334 |
| 2012-01-11..2017-01-11 | 2017-01-11..2018-01-11 | `{'top_n': 3}` | 1.52 |
| 2013-01-11..2018-01-11 | 2018-01-11..2019-01-11 | `{'top_n': 3}` | 1.682 |
| 2014-01-11..2019-01-11 | 2019-01-11..2020-01-11 | `{'top_n': 3}` | 1.532 |
| 2015-01-11..2020-01-11 | 2020-01-11..2021-01-11 | `{'top_n': 3}` | 0.666 |
| 2016-01-11..2021-01-11 | 2021-01-11..2022-01-11 | `{'top_n': 2}` | 0.652 |
| 2017-01-11..2022-01-11 | 2022-01-11..2023-01-11 | `{'top_n': 2}` | 0.67 |
| 2018-01-11..2023-01-11 | 2023-01-11..2024-01-11 | `{'top_n': 2}` | 0.483 |
| 2019-01-11..2024-01-11 | 2024-01-11..2024-12-31 | `{'top_n': 2}` | 0.421 |

## Data fixes applied

- GOLDBEES.NS 2019-12-19: one-day price-unit jump down by a factor of 100 (missing split adjustment or bad print); earlier prices rescaled to match
- GOLDBEES.NS 2019-12-23: one-day price-unit jump up by a factor of 100 (missing split adjustment or bad print); earlier prices rescaled to match
- NIFTYBEES.NS 2019-12-19: one-day price-unit jump down by a factor of 10 (missing split adjustment or bad print); earlier prices rescaled to match
- NIFTYBEES.NS 2019-12-23: one-day price-unit jump up by a factor of 10 (missing split adjustment or bad print); earlier prices rescaled to match

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
