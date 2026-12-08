# Paper trading report

Updated 2026-12-08 14:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,732 | +14.37% | 0 | - | 236 |
| benchmark | 227,111 | +13.56% | 0 | - | 237 |
| oracle | 217,414 | +8.71% | 0 | - | 233 |
| intramonth | 217,391 | +8.70% | 0 | - | 235 |
| random_hold | 212,565 | +6.28% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,370 | +5.68% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,652 | +3.83% | 3 | 67% | 414 |
| intraweek | 207,146 | +3.57% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,954 | +2.48% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,653 | -0.67% | 1 | 100% | 255 |
| snake_abs_conv | 198,465 | -0.77% | 1 | 100% | 255 |
| snake_viper_wild | 195,856 | -2.07% | 19 | 42% | 3,269 |
| snake_anaconda | 192,481 | -3.76% | 3 | 33% | 374 |
| snake_viper_tick | 191,272 | -4.36% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,425 | -13.29% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,360 (-4.32%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,300 | +0.58% |
| snake_abs_exit | +604 | +0.29% |
| benchmark_smallcap | +437 | +0.21% |
| intramonth | +262 | +0.12% |
| snake_anaconda | +233 | +0.12% |
| oracle | +160 | +0.07% |
| unified | +126 | +0.06% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -348 | -0.17% |
| random_hold | -348 | -0.16% |
| snake_abs | -352 | -0.18% |
| intraweek | -404 | -0.20% |
| snake_abs_exit_conv | -743 | -0.36% |
| snake_viper_wild | -750 | -0.38% |
| snake_viper_tick | -791 | -0.41% |
| gold | -1,019 | -0.58% |

Average per day so far: unified Rs +586, benchmark Rs +553, oracle Rs +355, intramonth Rs +355, random_hold Rs +256, snake_abs_exit Rs +247, snake_abs_exit_conv Rs +166, intraweek Rs +146, benchmark_smallcap Rs +110, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -33, snake_viper_wild Rs -101, snake_anaconda Rs -171, nifty_calls Rs -215, snake_viper_tick Rs -230, snake_nonews Rs -236, snake Rs -253, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.