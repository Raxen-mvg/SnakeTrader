# Paper trading report

Updated 2026-12-08 14:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,744 | +14.37% | 0 | - | 236 |
| benchmark | 227,241 | +13.62% | 0 | - | 237 |
| oracle | 217,472 | +8.74% | 0 | - | 233 |
| intramonth | 217,413 | +8.71% | 0 | - | 235 |
| random_hold | 212,472 | +6.24% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,289 | +5.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,588 | +3.79% | 3 | 67% | 414 |
| intraweek | 207,082 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,954 | +2.48% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,598 | -0.70% | 1 | 100% | 255 |
| snake_abs_conv | 198,410 | -0.80% | 1 | 100% | 255 |
| snake_viper_wild | 195,980 | -2.01% | 19 | 42% | 3,269 |
| snake_anaconda | 192,426 | -3.79% | 3 | 33% | 374 |
| snake_viper_tick | 191,393 | -4.30% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,540 | -13.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,365 (-4.32%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,431 | +0.63% |
| snake_abs_exit | +523 | +0.25% |
| benchmark_smallcap | +437 | +0.21% |
| intramonth | +284 | +0.13% |
| oracle | +218 | +0.10% |
| snake_anaconda | +177 | +0.09% |
| unified | +138 | +0.06% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -403 | -0.20% |
| snake_abs | -406 | -0.20% |
| random_hold | -441 | -0.21% |
| intraweek | -468 | -0.23% |
| snake_viper_wild | -627 | -0.32% |
| snake_viper_tick | -670 | -0.35% |
| snake_abs_exit_conv | -807 | -0.39% |
| gold | -904 | -0.52% |

Average per day so far: unified Rs +587, benchmark Rs +556, oracle Rs +357, intramonth Rs +355, random_hold Rs +255, snake_abs_exit Rs +245, snake_abs_exit_conv Rs +165, intraweek Rs +145, benchmark_smallcap Rs +110, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -98, snake_anaconda Rs -172, nifty_calls Rs -215, snake_viper_tick Rs -227, snake_nonews Rs -236, snake Rs -253, gold Rs -540

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.