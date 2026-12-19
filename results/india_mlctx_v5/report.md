# Experiment report: india_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261219T065019Z-4f283d` · commit `99aabb5` · data `3cc07eac20ad`
- Out-of-sample window: 2014-01-11 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital Rs 44,000, kill switch at Rs 22000 loss, whole shares, costs: india model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1423 | 0.1479 | 0.974 | -0.3631 | -0.2873 | 0.09 | 0.0002 | 0.0 | 0.439 | None | 183348.0 | None |
| stable_only | 0.1335 | 0.131 | 1.022 | -0.2146 | -0.146 | 5.69 | 0.0242 | -0.0088 | 0.5 | 0.0 | 168731.2 | None |
| active_only | 0.1032 | 0.2084 | 0.575 | -0.3939 | -0.2743 | 13.73 | 0.0604 | -0.0391 | 0.071 | 0.0 | 126174.4 | None |
| blend_fixed_90 | 0.1256 | 0.126 | 1.002 | -0.2111 | -0.1382 | 6.09 | 0.0308 | -0.0167 | 0.474 | 0.0 | 156552.0 | None |
| blend_fixed_80 | 0.1244 | 0.1259 | 0.994 | -0.2304 | -0.1371 | 7.1 | 0.0372 | -0.0179 | 0.464 | 0.0 | 154774.4 | None |
| blend_fixed_70 | 0.1259 | 0.1279 | 0.991 | -0.2237 | -0.128 | 8.02 | 0.0424 | -0.0164 | 0.46 | 0.0 | 157093.2 | None |
| blend_fixed_60 | 0.1256 | 0.1331 | 0.956 | -0.2462 | -0.1436 | 8.85 | 0.0463 | -0.0167 | 0.415 | 0.0 | 156613.6 | None |
| blend_fixed_50 | 0.1193 | 0.1411 | 0.87 | -0.2634 | -0.1643 | 9.66 | 0.0488 | -0.023 | 0.31 | 0.0 | 147518.8 | None |
| blend_vol_target | 0.121 | 0.1312 | 0.936 | -0.2462 | -0.1436 | 8.78 | 0.0451 | -0.0213 | 0.39 | 0.0 | 149802.4 | None |
| blend_drawdown_throttle | 0.1221 | 0.1266 | 0.973 | -0.2254 | -0.1506 | 8.08 | 0.0421 | -0.0202 | 0.437 | 0.0 | 151404.0 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2009-01-11..2014-01-11 | 2014-01-11..2015-01-11 | `{'top_n': 3}` | 0.515 |
| 2010-01-11..2015-01-11 | 2015-01-11..2016-01-11 | `{'top_n': 3}` | 0.792 |
| 2011-01-11..2016-01-11 | 2016-01-11..2017-01-11 | `{'top_n': 3}` | 0.57 |
| 2012-01-11..2017-01-11 | 2017-01-11..2018-01-11 | `{'top_n': 3}` | 0.85 |
| 2013-01-11..2018-01-11 | 2018-01-11..2019-01-11 | `{'top_n': 3}` | 0.646 |
| 2014-01-11..2019-01-11 | 2019-01-11..2020-01-11 | `{'top_n': 3}` | 0.61 |
| 2015-01-11..2020-01-11 | 2020-01-11..2021-01-11 | `{'top_n': 3}` | 0.403 |
| 2016-01-11..2021-01-11 | 2021-01-11..2022-01-11 | `{'top_n': 3}` | 0.683 |
| 2017-01-11..2022-01-11 | 2022-01-11..2023-01-11 | `{'top_n': 3}` | 0.75 |
| 2018-01-11..2023-01-11 | 2023-01-11..2024-01-11 | `{'top_n': 3}` | 0.38 |
| 2019-01-11..2024-01-11 | 2024-01-11..2024-12-31 | `{'top_n': 3}` | 0.544 |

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
