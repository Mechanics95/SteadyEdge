# Experiment report: us_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261205T094248Z-939a78` · commit `a220944` · data `879e5fa61b17`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1433 | 0.1672 | 0.885 | -0.3372 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2478.45 | None |
| stable_only | 0.1004 | 0.124 | 0.834 | -0.2623 | -0.2398 | 5.11 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1568.35 | None |
| active_only | 0.0755 | 0.1779 | 0.498 | -0.3585 | -0.258 | 17.48 | 0.0138 | -0.0678 | 0.618 | 0.0 | 1193.75 | None |
| blend_fixed_90 | 0.0988 | 0.1211 | 0.839 | -0.2594 | -0.2374 | 6.44 | 0.0059 | -0.0445 | 0.925 | 0.003 | 1541.3 | None |
| blend_fixed_80 | 0.097 | 0.1203 | 0.83 | -0.2571 | -0.2354 | 7.75 | 0.0071 | -0.0463 | 0.921 | 0.001 | 1511.45 | None |
| blend_fixed_70 | 0.095 | 0.1217 | 0.807 | -0.2571 | -0.2337 | 9.05 | 0.0082 | -0.0483 | 0.91 | 0.001 | 1479.05 | None |
| blend_fixed_60 | 0.0928 | 0.1252 | 0.772 | -0.258 | -0.2324 | 10.33 | 0.0092 | -0.0505 | 0.89 | 0.0 | 1444.2 | None |
| blend_fixed_50 | 0.0904 | 0.1306 | 0.728 | -0.2611 | -0.2314 | 11.6 | 0.0101 | -0.0529 | 0.86 | 0.0 | 1407.1 | None |
| blend_vol_target | 0.0898 | 0.1249 | 0.751 | -0.258 | -0.2324 | 10.34 | 0.009 | -0.0535 | 0.876 | 0.0 | 1398.0 | None |
| blend_drawdown_throttle | 0.0926 | 0.1209 | 0.793 | -0.2631 | -0.2414 | 8.86 | 0.0078 | -0.0507 | 0.902 | 0.001 | 1441.5 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 3}` | 0.119 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.403 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 3}` | 0.598 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 3}` | 0.37 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 2}` | 0.5 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 3}` | 0.67 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 2}` | 0.269 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 2}` | 0.384 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 2}` | 0.558 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.83 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 3}` | 0.422 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.589 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
