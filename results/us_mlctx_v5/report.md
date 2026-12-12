# Experiment report: us_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261212T160004Z-0b515b` · commit `28d9a28` · data `46cfa2f5bf12`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1432 | 0.1671 | 0.885 | -0.337 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2476.7 | None |
| stable_only | 0.1003 | 0.1239 | 0.834 | -0.2621 | -0.2396 | 5.1 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1567.0 | None |
| active_only | 0.1044 | 0.1918 | 0.615 | -0.4625 | -0.3138 | 17.41 | 0.0153 | -0.0388 | 0.755 | 0.011 | 1638.85 | None |
| blend_fixed_90 | 0.1018 | 0.1215 | 0.859 | -0.25 | -0.2324 | 6.22 | 0.0058 | -0.0414 | 0.934 | 0.004 | 1592.7 | None |
| blend_fixed_80 | 0.1037 | 0.1215 | 0.874 | -0.2464 | -0.2255 | 7.42 | 0.0069 | -0.0395 | 0.94 | 0.003 | 1626.9 | None |
| blend_fixed_70 | 0.104 | 0.124 | 0.861 | -0.2489 | -0.224 | 8.66 | 0.008 | -0.0392 | 0.935 | 0.002 | 1631.95 | None |
| blend_fixed_60 | 0.1052 | 0.1291 | 0.84 | -0.2622 | -0.2221 | 9.92 | 0.0092 | -0.038 | 0.926 | 0.002 | 1652.65 | None |
| blend_fixed_50 | 0.1056 | 0.1361 | 0.806 | -0.2951 | -0.2218 | 11.14 | 0.0103 | -0.0376 | 0.909 | 0.002 | 1659.8 | None |
| blend_vol_target | 0.1016 | 0.1269 | 0.827 | -0.2622 | -0.2215 | 9.94 | 0.009 | -0.0416 | 0.92 | 0.001 | 1590.3 | None |
| blend_drawdown_throttle | 0.1004 | 0.1205 | 0.855 | -0.2533 | -0.2361 | 8.65 | 0.0079 | -0.0428 | 0.932 | 0.003 | 1568.45 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 2}` | 0.19 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.5 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 2}` | 0.581 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 2}` | 0.169 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 2}` | 0.513 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 2}` | 0.77 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 2}` | 0.506 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 2}` | 0.761 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 2}` | 0.615 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.836 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.55 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.722 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
