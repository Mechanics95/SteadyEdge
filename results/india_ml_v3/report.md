# Experiment report: india_ml_v3

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261226T074145Z-090180` · commit `132d9bb` · data `898593ad94bf`
- Out-of-sample window: 2014-01-11 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital Rs 44,000, kill switch at Rs 22000 loss, whole shares, costs: india model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1424 | 0.148 | 0.974 | -0.3633 | -0.2875 | 0.09 | 0.0002 | 0.0 | 0.439 | None | 183546.0 | None |
| stable_only | 0.1336 | 0.1312 | 1.022 | -0.215 | -0.1462 | 5.7 | 0.0242 | -0.0088 | 0.5 | 0.0 | 168951.2 | None |
| active_only | 0.15 | 0.2182 | 0.75 | -0.4477 | -0.4042 | 15.15 | 0.1176 | 0.0076 | 0.188 | 0.002 | 197194.8 | None |
| blend_fixed_90 | 0.1243 | 0.1264 | 0.99 | -0.2379 | -0.1484 | 6.67 | 0.0468 | -0.0181 | 0.459 | 0.0 | 154646.8 | None |
| blend_fixed_80 | 0.1246 | 0.1265 | 0.991 | -0.2664 | -0.1513 | 7.87 | 0.0578 | -0.0178 | 0.461 | 0.0 | 155078.0 | None |
| blend_fixed_70 | 0.1258 | 0.1302 | 0.976 | -0.2875 | -0.1785 | 9.07 | 0.067 | -0.0166 | 0.44 | 0.0 | 156943.6 | None |
| blend_fixed_60 | 0.1262 | 0.1365 | 0.94 | -0.313 | -0.2168 | 10.07 | 0.0747 | -0.0162 | 0.395 | 0.0 | 157577.2 | None |
| blend_fixed_50 | 0.126 | 0.1461 | 0.886 | -0.3395 | -0.2497 | 11.14 | 0.0824 | -0.0164 | 0.33 | 0.0 | 157207.6 | None |
| blend_vol_target | 0.1242 | 0.1352 | 0.934 | -0.313 | -0.2168 | 10.04 | 0.0742 | -0.0182 | 0.389 | 0.0 | 154585.2 | None |
| blend_drawdown_throttle | 0.1237 | 0.1279 | 0.976 | -0.2708 | -0.158 | 8.75 | 0.0636 | -0.0187 | 0.441 | 0.0 | 153815.2 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2009-01-11..2014-01-11 | 2014-01-11..2015-01-11 | `{'top_n': 3}` | 0.956 |
| 2010-01-11..2015-01-11 | 2015-01-11..2016-01-11 | `{'top_n': 3}` | 1.362 |
| 2011-01-11..2016-01-11 | 2016-01-11..2017-01-11 | `{'top_n': 3}` | 1.339 |
| 2012-01-11..2017-01-11 | 2017-01-11..2018-01-11 | `{'top_n': 3}` | 1.525 |
| 2013-01-11..2018-01-11 | 2018-01-11..2019-01-11 | `{'top_n': 3}` | 1.652 |
| 2014-01-11..2019-01-11 | 2019-01-11..2020-01-11 | `{'top_n': 3}` | 1.469 |
| 2015-01-11..2020-01-11 | 2020-01-11..2021-01-11 | `{'top_n': 2}` | 0.729 |
| 2016-01-11..2021-01-11 | 2021-01-11..2022-01-11 | `{'top_n': 2}` | 0.776 |
| 2017-01-11..2022-01-11 | 2022-01-11..2023-01-11 | `{'top_n': 3}` | 0.727 |
| 2018-01-11..2023-01-11 | 2023-01-11..2024-01-11 | `{'top_n': 2}` | 0.551 |
| 2019-01-11..2024-01-11 | 2024-01-11..2024-12-31 | `{'top_n': 2}` | 0.47 |

## Data fixes applied

- GOLDBEES.NS 2019-12-19: one-day price-unit jump down by a factor of 100 (missing split adjustment or bad print); earlier prices rescaled to match
- GOLDBEES.NS 2019-12-23: one-day price-unit jump up by a factor of 100 (missing split adjustment or bad print); earlier prices rescaled to match
- NIFTYBEES.NS 2019-12-19: one-day price-unit jump down by a factor of 10 (missing split adjustment or bad print); earlier prices rescaled to match
- NIFTYBEES.NS 2019-12-23: one-day price-unit jump up by a factor of 10 (missing split adjustment or bad print); earlier prices rescaled to match

## How to read this

- `dsr` (Deflated Sharpe Ratio) is the probability the Sharpe is real after accounting for how many variants were tried. `dsr_vs_index` asks the same of the edge over the index; the promotion gate needs `dsr_vs_index` > 0.95.
- `cost_drag_pct_of_capital_per_year` is fees and slippage as a share of starting capital.
- `excess_cagr` is versus simply holding the benchmark (benchmark has no kill switch).
- `killed_on`: date the $-loss kill switch fired and the variant went to cash for good.
