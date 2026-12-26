# Experiment report: india_mlctx_v5

> Research output, not financial advice. Backtests are simulations on past data and do not guarantee future results.

- Run: `20261226T074158Z-9e1c47` · commit `132d9bb` · data `aea09418f821`
- Out-of-sample window: 2014-01-11 to 2024-12-31 (walk-forward; holdout sealed from 2025-01-01)
- Capital Rs 44,000, kill switch at Rs 22000 loss, whole shares, costs: india model
- Trials counted for this family so far: 130

## Results (out-of-sample only)

| variant | cagr | vol | sharpe | max_drawdown | worst_12m | annual_turnover | cost_drag_pct_of_capital_per_year | excess_cagr | dsr | dsr_vs_index | final_equity | killed_on |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| benchmark_buy_hold | 0.1423 | 0.1479 | 0.974 | -0.3631 | -0.2873 | 0.09 | 0.0002 | 0.0 | 0.439 | None | 183348.0 | None |
| stable_only | 0.1335 | 0.131 | 1.022 | -0.2146 | -0.146 | 5.69 | 0.0242 | -0.0088 | 0.5 | 0.0 | 168731.2 | None |
| active_only | 0.1095 | 0.2081 | 0.603 | -0.3939 | -0.2743 | 13.57 | 0.061 | -0.0328 | 0.084 | 0.0 | 134200.0 | None |
| blend_fixed_90 | 0.127 | 0.126 | 1.012 | -0.2111 | -0.1382 | 6.08 | 0.0308 | -0.0153 | 0.487 | 0.0 | 158721.2 | None |
| blend_fixed_80 | 0.1253 | 0.1259 | 1.001 | -0.2304 | -0.1371 | 7.05 | 0.037 | -0.017 | 0.473 | 0.0 | 156160.4 | None |
| blend_fixed_70 | 0.1272 | 0.1277 | 1.001 | -0.2237 | -0.128 | 7.98 | 0.0422 | -0.0151 | 0.473 | 0.0 | 158954.4 | None |
| blend_fixed_60 | 0.1275 | 0.1327 | 0.97 | -0.2462 | -0.1436 | 8.75 | 0.0459 | -0.0148 | 0.433 | 0.0 | 159416.4 | None |
| blend_fixed_50 | 0.1232 | 0.1406 | 0.897 | -0.2634 | -0.1643 | 9.55 | 0.0488 | -0.0191 | 0.341 | 0.0 | 153001.2 | None |
| blend_vol_target | 0.1222 | 0.1312 | 0.944 | -0.2462 | -0.1436 | 8.69 | 0.0447 | -0.0201 | 0.401 | 0.0 | 151606.4 | None |
| blend_drawdown_throttle | 0.1233 | 0.1266 | 0.982 | -0.2254 | -0.1506 | 8.03 | 0.0419 | -0.019 | 0.448 | 0.0 | 153221.2 | None |

## Walk-forward choices for the active sleeve

| train | test | chosen params | train Sharpe |
|---|---|---|---|
| 2009-01-11..2014-01-11 | 2014-01-11..2015-01-11 | `{'top_n': 3}` | 0.55 |
| 2010-01-11..2015-01-11 | 2015-01-11..2016-01-11 | `{'top_n': 3}` | 0.824 |
| 2011-01-11..2016-01-11 | 2016-01-11..2017-01-11 | `{'top_n': 3}` | 0.598 |
| 2012-01-11..2017-01-11 | 2017-01-11..2018-01-11 | `{'top_n': 3}` | 0.873 |
| 2013-01-11..2018-01-11 | 2018-01-11..2019-01-11 | `{'top_n': 3}` | 0.647 |
| 2014-01-11..2019-01-11 | 2019-01-11..2020-01-11 | `{'top_n': 3}` | 0.61 |
| 2015-01-11..2020-01-11 | 2020-01-11..2021-01-11 | `{'top_n': 3}` | 0.405 |
| 2016-01-11..2021-01-11 | 2021-01-11..2022-01-11 | `{'top_n': 3}` | 0.711 |
| 2017-01-11..2022-01-11 | 2022-01-11..2023-01-11 | `{'top_n': 3}` | 0.778 |
| 2018-01-11..2023-01-11 | 2023-01-11..2024-01-11 | `{'top_n': 3}` | 0.429 |
| 2019-01-11..2024-01-11 | 2024-01-11..2024-12-31 | `{'top_n': 3}` | 0.595 |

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
