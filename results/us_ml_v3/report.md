# Experiment report: us_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20270102T081738Z-e84fa6` · commit `e77442a` · data `41e0e3666e36`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1433 | 0.1672 | 0.885 | -0.3372 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2478.45 | None |
| stable_only | 0.1004 | 0.124 | 0.834 | -0.2623 | -0.2398 | 5.11 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1568.35 | None |
| active_only | 0.0855 | 0.1728 | 0.562 | -0.3689 | -0.27 | 17.06 | 0.0136 | -0.0578 | 0.697 | 0.0 | 1333.7 | None |
| blend_fixed_90 | 0.0998 | 0.1211 | 0.846 | -0.2565 | -0.2323 | 6.4 | 0.0059 | -0.0435 | 0.929 | 0.003 | 1559.0 | None |
| blend_fixed_80 | 0.0991 | 0.1202 | 0.846 | -0.2516 | -0.2252 | 7.67 | 0.007 | -0.0442 | 0.929 | 0.002 | 1546.5 | None |
| blend_fixed_70 | 0.0981 | 0.1213 | 0.833 | -0.2496 | -0.2183 | 8.93 | 0.0081 | -0.0452 | 0.923 | 0.001 | 1531.0 | None |
| blend_fixed_60 | 0.097 | 0.1244 | 0.807 | -0.2521 | -0.2118 | 10.18 | 0.0091 | -0.0463 | 0.91 | 0.0 | 1512.5 | None |
| blend_fixed_50 | 0.0957 | 0.1292 | 0.773 | -0.2562 | -0.2062 | 11.41 | 0.01 | -0.0476 | 0.89 | 0.0 | 1491.1 | None |
| blend_vol_target | 0.0939 | 0.1241 | 0.785 | -0.2521 | -0.2118 | 10.19 | 0.0089 | -0.0494 | 0.898 | 0.0 | 1460.85 | None |
| blend_drawdown_throttle | 0.0944 | 0.1205 | 0.809 | -0.2513 | -0.2231 | 8.87 | 0.0079 | -0.0489 | 0.911 | 0.001 | 1468.95 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 3}` | 0.07 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.334 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 3}` | 0.538 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 3}` | 0.307 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 3}` | 0.422 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 3}` | 0.691 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 3}` | 0.285 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 3}` | 0.392 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 3}` | 0.608 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.915 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.523 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.68 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
