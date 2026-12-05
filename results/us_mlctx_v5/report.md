# Experiment report: us_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261205T094313Z-a48747` · commit `a220944` · data `76c5843d18fb`
- Out-of-sample window: 2013-01-14 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital $500, kill switch at $250 loss, fractional shares, costs: us model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1432 | 0.1671 | 0.885 | -0.337 | -0.1973 | 0.08 | 0.0 | 0.0 | 0.946 | None | 2476.7 | None |
| stable_only | 0.1003 | 0.1239 | 0.834 | -0.2621 | -0.2396 | 5.1 | 0.0047 | -0.0429 | 0.923 | 0.005 | 1567.0 | None |
| active_only | 0.1041 | 0.1882 | 0.621 | -0.4625 | -0.3089 | 18.02 | 0.016 | -0.0391 | 0.762 | 0.009 | 1633.6 | None |
| blend_fixed_90 | 0.1018 | 0.1211 | 0.862 | -0.2491 | -0.2312 | 6.27 | 0.0058 | -0.0414 | 0.935 | 0.004 | 1593.25 | None |
| blend_fixed_80 | 0.1036 | 0.1205 | 0.879 | -0.2426 | -0.2229 | 7.55 | 0.0071 | -0.0396 | 0.942 | 0.003 | 1624.95 | None |
| blend_fixed_70 | 0.1038 | 0.1226 | 0.867 | -0.2435 | -0.2191 | 8.85 | 0.0082 | -0.0394 | 0.938 | 0.002 | 1628.15 | None |
| blend_fixed_60 | 0.1056 | 0.1273 | 0.853 | -0.2622 | -0.2148 | 10.15 | 0.0095 | -0.0376 | 0.932 | 0.002 | 1660.5 | None |
| blend_fixed_50 | 0.1061 | 0.1339 | 0.821 | -0.2951 | -0.2128 | 11.43 | 0.0106 | -0.0371 | 0.917 | 0.002 | 1669.25 | None |
| blend_vol_target | 0.1011 | 0.1255 | 0.831 | -0.2622 | -0.214 | 10.15 | 0.0092 | -0.0421 | 0.922 | 0.001 | 1581.15 | None |
| blend_drawdown_throttle | 0.1001 | 0.1194 | 0.86 | -0.2518 | -0.2341 | 8.9 | 0.0082 | -0.0431 | 0.935 | 0.003 | 1564.4 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2008-01-14..2013-01-14 | 2013-01-14..2014-01-14 | `{'top_n': 2}` | 0.19 |
| 2009-01-14..2014-01-14 | 2014-01-14..2015-01-14 | `{'top_n': 3}` | 0.5 |
| 2010-01-14..2015-01-14 | 2015-01-14..2016-01-14 | `{'top_n': 2}` | 0.581 |
| 2011-01-14..2016-01-14 | 2016-01-14..2017-01-14 | `{'top_n': 2}` | 0.2 |
| 2012-01-14..2017-01-14 | 2017-01-14..2018-01-14 | `{'top_n': 2}` | 0.531 |
| 2013-01-14..2018-01-14 | 2018-01-14..2019-01-14 | `{'top_n': 2}` | 0.788 |
| 2014-01-14..2019-01-14 | 2019-01-14..2020-01-14 | `{'top_n': 2}` | 0.525 |
| 2015-01-14..2020-01-14 | 2020-01-14..2021-01-14 | `{'top_n': 2}` | 0.797 |
| 2016-01-14..2021-01-14 | 2021-01-14..2022-01-14 | `{'top_n': 2}` | 0.63 |
| 2017-01-14..2022-01-14 | 2022-01-14..2023-01-14 | `{'top_n': 2}` | 0.843 |
| 2018-01-14..2023-01-14 | 2023-01-14..2024-01-14 | `{'top_n': 2}` | 0.561 |
| 2019-01-14..2024-01-14 | 2024-01-14..2024-12-31 | `{'top_n': 2}` | 0.686 |

## Data fixes applied

- none

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
