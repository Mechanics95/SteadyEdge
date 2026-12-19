# Experiment report: us_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261219T065120Z-3e2b1c` · commit `99aabb5` · data `fa8216517687`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1432 | 0.1671 | 0.885 | -0.337 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2476.7 | None |
| stable_only | 0.1003 | 0.1239 | 0.834 | -0.2621 | -0.2396 | 5.1 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1567.0 | None |
| active_only | 0.1079 | 0.1914 | 0.632 | -0.4625 | -0.3138 | 17.65 | 0.0158 | -0.0353 | 0.773 | 0.013 | 1702.45 | None |
| blend_fixed_90 | 0.1022 | 0.1214 | 0.863 | -0.2498 | -0.2322 | 6.24 | 0.0058 | -0.041 | 0.936 | 0.004 | 1600.0 | None |
| blend_fixed_80 | 0.1043 | 0.1212 | 0.879 | -0.2478 | -0.2269 | 7.49 | 0.007 | -0.0389 | 0.942 | 0.003 | 1635.8 | None |
| blend_fixed_70 | 0.1052 | 0.1236 | 0.871 | -0.2481 | -0.2233 | 8.74 | 0.0082 | -0.038 | 0.939 | 0.003 | 1652.45 | None |
| blend_fixed_60 | 0.1072 | 0.1287 | 0.856 | -0.2622 | -0.2213 | 10.01 | 0.0094 | -0.036 | 0.933 | 0.002 | 1688.85 | None |
| blend_fixed_50 | 0.1075 | 0.1355 | 0.821 | -0.2951 | -0.2219 | 11.26 | 0.0105 | -0.0357 | 0.917 | 0.002 | 1694.2 | None |
| blend_vol_target | 0.1034 | 0.1265 | 0.841 | -0.2622 | -0.2223 | 10.03 | 0.0092 | -0.0398 | 0.927 | 0.002 | 1620.25 | None |
| blend_drawdown_throttle | 0.101 | 0.1202 | 0.861 | -0.2544 | -0.2371 | 8.78 | 0.0081 | -0.0422 | 0.935 | 0.003 | 1579.05 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 2}` | 0.19 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.5 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 2}` | 0.581 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 2}` | 0.209 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 2}` | 0.546 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 2}` | 0.807 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 2}` | 0.54 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 2}` | 0.796 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 2}` | 0.588 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.863 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.574 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.736 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
