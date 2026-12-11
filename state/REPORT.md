# Paper trading report

Updated 2026-12-11 14:19 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,568 | +13.28% | 0 | - | 237 |
| unified | 221,840 | +10.92% | 0 | - | 236 |
| oracle | 216,149 | +8.07% | 1 | 0% | 279 |
| random_hold | 212,804 | +6.40% | 16 | 69% | 1,247 |
| intramonth | 212,545 | +6.27% | 0 | - | 235 |
| snake_abs_exit | 211,073 | +5.54% | 2 | 50% | 345 |
| intraweek | 207,858 | +3.93% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,120 | +3.56% | 3 | 67% | 414 |
| benchmark_smallcap | 204,237 | +2.12% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,411 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,236 | -0.38% | 1 | 100% | 255 |
| snake_anaconda | 193,028 | -3.49% | 3 | 33% | 374 |
| snake_viper_wild | 189,491 | -5.25% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,101 | -7.45% | 18 | 39% | 3,056 |
| gold | 170,827 | -14.59% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,622 (-5.69%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,561 | +0.69% |
| intraweek | +1,125 | +0.54% |
| snake_viper_wild | +450 | +0.24% |
| snake_viper_tick | +404 | +0.22% |
| random_hold | +253 | +0.12% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -244 | -0.12% |
| benchmark_smallcap | -392 | -0.19% |
| snake_anaconda | -708 | -0.36% |
| oracle | -848 | -0.39% |
| snake_abs_exit_conv | -1,004 | -0.48% |
| snake_abs | -1,029 | -0.51% |
| snake_abs_conv | -1,046 | -0.52% |
| gold | -2,548 | -1.47% |
| intramonth | -3,969 | -1.83% |
| unified | -4,108 | -1.82% |

Average per day so far: benchmark Rs +511, unified Rs +420, oracle Rs +311, random_hold Rs +246, intramonth Rs +241, snake_abs_exit Rs +226, intraweek Rs +151, snake_abs_exit_conv Rs +145, benchmark_smallcap Rs +88, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_anaconda Rs -148, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_wild Rs -239, snake_viper_tick Rs -363, gold Rs -561

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.