# Experiment report: us_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261226T074243Z-001d3d` · commit `132d9bb` · data `c652196a9423`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1433 | 0.1672 | 0.885 | -0.3372 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2478.45 | None |
| stable_only | 0.1004 | 0.124 | 0.834 | -0.2623 | -0.2398 | 5.11 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1568.35 | None |
| active_only | 0.0854 | 0.1721 | 0.562 | -0.3689 | -0.2676 | 17.39 | 0.0139 | -0.0579 | 0.698 | 0.0 | 1331.35 | None |
| blend_fixed_90 | 0.0998 | 0.1211 | 0.846 | -0.2557 | -0.2344 | 6.43 | 0.0059 | -0.0435 | 0.929 | 0.003 | 1558.5 | None |
| blend_fixed_80 | 0.099 | 0.1202 | 0.846 | -0.2498 | -0.2293 | 7.74 | 0.0071 | -0.0443 | 0.929 | 0.002 | 1545.6 | None |
| blend_fixed_70 | 0.0981 | 0.1213 | 0.832 | -0.246 | -0.2245 | 9.03 | 0.0082 | -0.0452 | 0.923 | 0.001 | 1529.7 | None |
| blend_fixed_60 | 0.0969 | 0.1243 | 0.807 | -0.2461 | -0.2216 | 10.31 | 0.0092 | -0.0464 | 0.91 | 0.0 | 1510.85 | None |
| blend_fixed_50 | 0.0956 | 0.129 | 0.773 | -0.2491 | -0.2214 | 11.57 | 0.0102 | -0.0477 | 0.89 | 0.0 | 1489.15 | None |
| blend_vol_target | 0.0938 | 0.124 | 0.786 | -0.2461 | -0.2216 | 10.3 | 0.009 | -0.0495 | 0.898 | 0.0 | 1460.7 | None |
| blend_drawdown_throttle | 0.0935 | 0.1205 | 0.803 | -0.2573 | -0.2366 | 8.93 | 0.0079 | -0.0498 | 0.907 | 0.001 | 1455.65 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 3}` | 0.098 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.37 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 3}` | 0.576 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 3}` | 0.35 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 3}` | 0.504 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 3}` | 0.733 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 3}` | 0.313 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 3}` | 0.424 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 3}` | 0.601 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.799 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.424 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.601 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
