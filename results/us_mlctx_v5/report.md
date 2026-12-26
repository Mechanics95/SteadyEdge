# Experiment report: us_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261226T074257Z-ad1785` · commit `132d9bb` · data `f974beb97e5d`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1432 | 0.1671 | 0.885 | -0.337 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2476.7 | None |
| stable_only | 0.1003 | 0.1239 | 0.834 | -0.2621 | -0.2396 | 5.1 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1567.0 | None |
| active_only | 0.0805 | 0.1936 | 0.498 | -0.484 | -0.3412 | 16.88 | 0.0138 | -0.0627 | 0.616 | 0.001 | 1261.6 | None |
| blend_fixed_90 | 0.0992 | 0.1215 | 0.839 | -0.2544 | -0.2354 | 6.17 | 0.0057 | -0.044 | 0.925 | 0.003 | 1548.0 | None |
| blend_fixed_80 | 0.0989 | 0.1214 | 0.838 | -0.2465 | -0.2314 | 7.29 | 0.0067 | -0.0443 | 0.925 | 0.002 | 1543.65 | None |
| blend_fixed_70 | 0.0971 | 0.1239 | 0.811 | -0.2419 | -0.2274 | 8.5 | 0.0077 | -0.0461 | 0.911 | 0.001 | 1513.95 | None |
| blend_fixed_60 | 0.0952 | 0.129 | 0.77 | -0.2729 | -0.2229 | 9.7 | 0.0087 | -0.048 | 0.888 | 0.0 | 1482.8 | None |
| blend_fixed_50 | 0.0944 | 0.1365 | 0.73 | -0.3073 | -0.2193 | 10.87 | 0.0097 | -0.0488 | 0.86 | 0.0 | 1470.25 | None |
| blend_vol_target | 0.0919 | 0.1269 | 0.757 | -0.2729 | -0.2224 | 9.71 | 0.0086 | -0.0513 | 0.879 | 0.0 | 1429.65 | None |
| blend_drawdown_throttle | 0.0958 | 0.1197 | 0.824 | -0.2552 | -0.2361 | 8.63 | 0.0078 | -0.0474 | 0.918 | 0.002 | 1491.75 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 2}` | 0.182 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.506 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 3}` | 0.613 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 3}` | 0.205 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 3}` | 0.552 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 3}` | 0.804 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 2}` | 0.441 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 2}` | 0.744 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 3}` | 0.561 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 3}` | 0.718 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.44 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 3}` | 0.648 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
