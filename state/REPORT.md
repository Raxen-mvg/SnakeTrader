# Paper trading report

Updated 2026-12-11 14:04 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,407 | +13.20% | 0 | - | 237 |
| unified | 222,760 | +11.38% | 0 | - | 236 |
| oracle | 216,309 | +8.15% | 1 | 0% | 279 |
| intramonth | 213,191 | +6.60% | 0 | - | 235 |
| random_hold | 212,798 | +6.40% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,907 | +5.45% | 2 | 50% | 345 |
| intraweek | 207,959 | +3.98% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,437 | +3.72% | 3 | 67% | 414 |
| benchmark_smallcap | 204,136 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,312 | -0.34% | 1 | 100% | 255 |
| snake_abs_conv | 199,132 | -0.43% | 1 | 100% | 255 |
| snake_anaconda | 192,751 | -3.62% | 3 | 33% | 374 |
| snake_viper_wild | 191,350 | -4.33% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,924 | -6.54% | 18 | 39% | 3,056 |
| gold | 170,844 | -14.58% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,949 (-5.53%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,308 | +1.22% |
| snake_viper_tick | +2,226 | +1.21% |
| benchmark | +1,400 | +0.62% |
| intraweek | +1,226 | +0.59% |
| random_hold | +247 | +0.12% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -410 | -0.19% |
| benchmark_smallcap | -493 | -0.24% |
| snake_abs_exit_conv | -687 | -0.33% |
| oracle | -688 | -0.32% |
| snake_anaconda | -984 | -0.51% |
| snake_abs | -1,128 | -0.56% |
| snake_abs_conv | -1,150 | -0.57% |
| gold | -2,532 | -1.46% |
| unified | -3,188 | -1.41% |
| intramonth | -3,323 | -1.53% |

Average per day so far: benchmark Rs +508, unified Rs +438, oracle Rs +314, intramonth Rs +254, random_hold Rs +246, snake_abs_exit Rs +223, intraweek Rs +153, snake_abs_exit_conv Rs +152, benchmark_smallcap Rs +86, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -14, snake_abs_conv Rs -18, snake_anaconda Rs -154, snake_viper_wild Rs -197, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -319, gold Rs -561

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.