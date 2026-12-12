# Experiment report: india_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261212T155852Z-5a2986` · commit `28d9a28` · data `98eecd50c917`
- Out-of-sample window: 2014-01-11 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital Rs 44,000, kill switch at Rs 22000 loss, whole shares, costs: india model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1423 | 0.1479 | 0.974 | -0.3631 | -0.2873 | 0.09 | 0.0002 | 0.0 | 0.439 | None | 183348.0 | None |
| stable_only | 0.1335 | 0.131 | 1.022 | -0.2146 | -0.146 | 5.69 | 0.0242 | -0.0088 | 0.5 | 0.0 | 168731.2 | None |
| active_only | 0.1147 | 0.2071 | 0.628 | -0.3786 | -0.2743 | 13.44 | 0.0627 | -0.0276 | 0.097 | 0.0 | 141077.2 | None |
| blend_fixed_90 | 0.127 | 0.126 | 1.012 | -0.2122 | -0.1393 | 6.07 | 0.0308 | -0.0153 | 0.487 | 0.0 | 158782.8 | None |
| blend_fixed_80 | 0.1263 | 0.1258 | 1.009 | -0.2238 | -0.1325 | 7.02 | 0.0371 | -0.016 | 0.483 | 0.0 | 157687.2 | None |
| blend_fixed_70 | 0.1295 | 0.1274 | 1.02 | -0.2123 | -0.128 | 7.92 | 0.0424 | -0.0128 | 0.497 | 0.0 | 162588.8 | None |
| blend_fixed_60 | 0.1275 | 0.1327 | 0.971 | -0.2367 | -0.1424 | 8.71 | 0.046 | -0.0148 | 0.434 | 0.0 | 159473.6 | None |
| blend_fixed_50 | 0.1255 | 0.1403 | 0.913 | -0.2515 | -0.1579 | 9.52 | 0.0496 | -0.0168 | 0.362 | 0.0 | 156508.0 | None |
| blend_vol_target | 0.1254 | 0.131 | 0.968 | -0.2367 | -0.1424 | 8.67 | 0.0453 | -0.0169 | 0.43 | 0.0 | 156314.4 | None |
| blend_drawdown_throttle | 0.1228 | 0.1263 | 0.98 | -0.2438 | -0.1431 | 7.93 | 0.0416 | -0.0195 | 0.446 | 0.0 | 152429.2 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2009-01-11..2014-01-11 | 2014-01-11..2015-01-11 | `{'top_n': 3}` | 0.643 |
| 2010-01-11..2015-01-11 | 2015-01-11..2016-01-11 | `{'top_n': 3}` | 0.91 |
| 2011-01-11..2016-01-11 | 2016-01-11..2017-01-11 | `{'top_n': 3}` | 0.68 |
| 2012-01-11..2017-01-11 | 2017-01-11..2018-01-11 | `{'top_n': 3}` | 0.97 |
| 2013-01-11..2018-01-11 | 2018-01-11..2019-01-11 | `{'top_n': 3}` | 0.739 |
| 2014-01-11..2019-01-11 | 2019-01-11..2020-01-11 | `{'top_n': 3}` | 0.625 |
| 2015-01-11..2020-01-11 | 2020-01-11..2021-01-11 | `{'top_n': 3}` | 0.454 |
| 2016-01-11..2021-01-11 | 2021-01-11..2022-01-11 | `{'top_n': 3}` | 0.755 |
| 2017-01-11..2022-01-11 | 2022-01-11..2023-01-11 | `{'top_n': 3}` | 0.809 |
| 2018-01-11..2023-01-11 | 2023-01-11..2024-01-11 | `{'top_n': 3}` | 0.461 |
| 2019-01-11..2024-01-11 | 2024-01-11..2024-12-31 | `{'top_n': 3}` | 0.63 |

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
