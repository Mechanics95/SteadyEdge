# Experiment report: us_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20270102T081801Z-e71221` · commit `e77442a` · data `b572bbd740e4`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1432 | 0.1671 | 0.885 | -0.337 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2476.7 | None |
| stable_only | 0.1003 | 0.1239 | 0.834 | -0.2621 | -0.2396 | 5.1 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1567.0 | None |
| active_only | 0.0965 | 0.1911 | 0.578 | -0.4625 | -0.3138 | 17.52 | 0.0151 | -0.0467 | 0.716 | 0.005 | 1504.05 | None |
| blend_fixed_90 | 0.1008 | 0.1215 | 0.851 | -0.2514 | -0.2342 | 6.23 | 0.0058 | -0.0424 | 0.931 | 0.004 | 1574.95 | None |
| blend_fixed_80 | 0.1015 | 0.1213 | 0.859 | -0.2479 | -0.2306 | 7.42 | 0.0069 | -0.0417 | 0.934 | 0.003 | 1588.6 | None |
| blend_fixed_70 | 0.1022 | 0.1237 | 0.849 | -0.2491 | -0.233 | 8.71 | 0.008 | -0.041 | 0.93 | 0.002 | 1599.5 | None |
| blend_fixed_60 | 0.1029 | 0.1288 | 0.825 | -0.2622 | -0.2343 | 9.95 | 0.0092 | -0.0403 | 0.919 | 0.001 | 1612.35 | None |
| blend_fixed_50 | 0.1021 | 0.1356 | 0.785 | -0.2951 | -0.2368 | 11.18 | 0.0102 | -0.0411 | 0.898 | 0.001 | 1598.25 | None |
| blend_vol_target | 0.098 | 0.127 | 0.8 | -0.2622 | -0.2347 | 9.93 | 0.0089 | -0.0452 | 0.906 | 0.001 | 1528.2 | None |
| blend_drawdown_throttle | 0.0994 | 0.1202 | 0.849 | -0.2438 | -0.2287 | 8.82 | 0.008 | -0.0438 | 0.93 | 0.002 | 1552.0 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 2}` | 0.19 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.476 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 2}` | 0.575 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 2}` | 0.189 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 2}` | 0.524 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 2}` | 0.787 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 2}` | 0.505 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 2}` | 0.779 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 2}` | 0.553 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.758 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.467 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.629 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
