# Experiment report: india_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261212T155836Z-fd3d22` · commit `28d9a28` · data `b729a83ba206`
- Out-of-sample window: 2014-01-11 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital Rs 44,000, kill switch at Rs 22000 loss, whole shares, costs: india model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1424 | 0.148 | 0.974 | -0.3633 | -0.2875 | 0.09 | 0.0002 | 0.0 | 0.439 | None | 183546.0 | None |
| stable_only | 0.1336 | 0.1312 | 1.022 | -0.215 | -0.1462 | 5.7 | 0.0242 | -0.0088 | 0.5 | 0.0 | 168951.2 | None |
| active_only | 0.1603 | 0.2211 | 0.783 | -0.4399 | -0.4074 | 15.22 | 0.1156 | 0.0179 | 0.219 | 0.003 | 216994.8 | None |
| blend_fixed_90 | 0.1253 | 0.1267 | 0.995 | -0.2395 | -0.1499 | 6.7 | 0.0466 | -0.0171 | 0.465 | 0.0 | 156094.4 | None |
| blend_fixed_80 | 0.1266 | 0.1269 | 1.003 | -0.2685 | -0.1525 | 7.88 | 0.0569 | -0.0158 | 0.476 | 0.0 | 158180.0 | None |
| blend_fixed_70 | 0.1291 | 0.1309 | 0.993 | -0.2854 | -0.179 | 9.04 | 0.0654 | -0.0133 | 0.463 | 0.0 | 161933.2 | None |
| blend_fixed_60 | 0.1305 | 0.1376 | 0.961 | -0.3129 | -0.218 | 10.1 | 0.0732 | -0.0119 | 0.421 | 0.0 | 164032.0 | None |
| blend_fixed_50 | 0.1312 | 0.1472 | 0.911 | -0.3332 | -0.249 | 11.14 | 0.0808 | -0.0112 | 0.36 | 0.0 | 165140.8 | None |
| blend_vol_target | 0.1275 | 0.1362 | 0.949 | -0.3129 | -0.218 | 10.03 | 0.0724 | -0.0149 | 0.408 | 0.0 | 159464.8 | None |
| blend_drawdown_throttle | 0.1223 | 0.1288 | 0.96 | -0.2673 | -0.1575 | 8.96 | 0.063 | -0.0201 | 0.42 | 0.0 | 151694.4 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2009-01-11..2014-01-11 | 2014-01-11..2015-01-11 | `{'top_n': 2}` | 0.978 |
| 2010-01-11..2015-01-11 | 2015-01-11..2016-01-11 | `{'top_n': 3}` | 1.39 |
| 2011-01-11..2016-01-11 | 2016-01-11..2017-01-11 | `{'top_n': 3}` | 1.324 |
| 2012-01-11..2017-01-11 | 2017-01-11..2018-01-11 | `{'top_n': 3}` | 1.513 |
| 2013-01-11..2018-01-11 | 2018-01-11..2019-01-11 | `{'top_n': 3}` | 1.639 |
| 2014-01-11..2019-01-11 | 2019-01-11..2020-01-11 | `{'top_n': 3}` | 1.445 |
| 2015-01-11..2020-01-11 | 2020-01-11..2021-01-11 | `{'top_n': 2}` | 0.747 |
| 2016-01-11..2021-01-11 | 2021-01-11..2022-01-11 | `{'top_n': 2}` | 0.784 |
| 2017-01-11..2022-01-11 | 2022-01-11..2023-01-11 | `{'top_n': 2}` | 0.812 |
| 2018-01-11..2023-01-11 | 2023-01-11..2024-01-11 | `{'top_n': 2}` | 0.62 |
| 2019-01-11..2024-01-11 | 2024-01-11..2024-12-31 | `{'top_n': 2}` | 0.529 |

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
