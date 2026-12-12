# Experiment report: us_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261212T155947Z-f93397` · commit `28d9a28` · data `29bdbaf3dcdc`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1433 | 0.1672 | 0.885 | -0.3372 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2478.45 | None |
| stable_only | 0.1004 | 0.124 | 0.834 | -0.2623 | -0.2398 | 5.11 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1568.35 | None |
| active_only | 0.0774 | 0.1713 | 0.521 | -0.3689 | -0.2661 | 16.94 | 0.014 | -0.0659 | 0.647 | 0.0 | 1219.2 | None |
| blend_fixed_90 | 0.099 | 0.1211 | 0.84 | -0.2593 | -0.2373 | 6.38 | 0.0059 | -0.0443 | 0.926 | 0.003 | 1545.45 | None |
| blend_fixed_80 | 0.0975 | 0.1202 | 0.834 | -0.2569 | -0.2351 | 7.65 | 0.007 | -0.0458 | 0.923 | 0.002 | 1519.9 | None |
| blend_fixed_70 | 0.0958 | 0.1212 | 0.816 | -0.2569 | -0.2333 | 8.89 | 0.0081 | -0.0475 | 0.914 | 0.001 | 1491.85 | None |
| blend_fixed_60 | 0.0939 | 0.1241 | 0.786 | -0.2577 | -0.2318 | 10.13 | 0.0092 | -0.0494 | 0.898 | 0.0 | 1461.45 | None |
| blend_fixed_50 | 0.0918 | 0.1287 | 0.747 | -0.2607 | -0.2307 | 11.35 | 0.0102 | -0.0515 | 0.873 | 0.0 | 1428.85 | None |
| blend_vol_target | 0.0911 | 0.1236 | 0.768 | -0.2577 | -0.2318 | 10.11 | 0.009 | -0.0522 | 0.886 | 0.0 | 1417.55 | None |
| blend_drawdown_throttle | 0.0925 | 0.1206 | 0.795 | -0.2628 | -0.241 | 8.74 | 0.0078 | -0.0508 | 0.903 | 0.001 | 1439.9 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 3}` | 0.1 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.383 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 3}` | 0.601 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 3}` | 0.425 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 3}` | 0.585 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 3}` | 0.807 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 3}` | 0.381 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 3}` | 0.469 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 3}` | 0.592 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.824 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 3}` | 0.439 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 3}` | 0.577 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
