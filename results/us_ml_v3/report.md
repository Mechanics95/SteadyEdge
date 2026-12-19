# Experiment report: us_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261219T065105Z-d0a428` · commit `99aabb5` · data `9a4409fc520d`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1433 | 0.1672 | 0.885 | -0.3372 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2478.45 | None |
| stable_only | 0.1004 | 0.124 | 0.834 | -0.2623 | -0.2398 | 5.11 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1568.35 | None |
| active_only | 0.0652 | 0.1707 | 0.456 | -0.3689 | -0.2661 | 17.21 | 0.0132 | -0.0781 | 0.561 | 0.0 | 1063.85 | None |
| blend_fixed_90 | 0.0977 | 0.121 | 0.832 | -0.2582 | -0.2349 | 6.41 | 0.0059 | -0.0456 | 0.922 | 0.003 | 1523.55 | None |
| blend_fixed_80 | 0.0949 | 0.1198 | 0.817 | -0.255 | -0.2302 | 7.7 | 0.007 | -0.0484 | 0.914 | 0.001 | 1477.1 | None |
| blend_fixed_70 | 0.0918 | 0.1207 | 0.789 | -0.2539 | -0.226 | 8.97 | 0.008 | -0.0515 | 0.899 | 0.0 | 1429.2 | None |
| blend_fixed_60 | 0.0887 | 0.1235 | 0.75 | -0.2538 | -0.222 | 10.23 | 0.009 | -0.0546 | 0.875 | 0.0 | 1380.1 | None |
| blend_fixed_50 | 0.0853 | 0.1281 | 0.703 | -0.2563 | -0.2183 | 11.48 | 0.0099 | -0.058 | 0.84 | 0.0 | 1330.0 | None |
| blend_vol_target | 0.0858 | 0.1233 | 0.729 | -0.2538 | -0.222 | 10.24 | 0.0089 | -0.0575 | 0.86 | 0.0 | 1336.85 | None |
| blend_drawdown_throttle | 0.0896 | 0.12 | 0.776 | -0.2603 | -0.2344 | 8.78 | 0.0077 | -0.0537 | 0.891 | 0.0 | 1395.05 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 3}` | 0.098 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.366 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 3}` | 0.571 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 3}` | 0.336 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 3}` | 0.483 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 3}` | 0.703 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 3}` | 0.304 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 3}` | 0.409 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 3}` | 0.571 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.744 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 3}` | 0.376 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 3}` | 0.496 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
