# Paper trading report

Updated 2026-12-08 13:43 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,910 | +14.46% | 0 | - | 236 |
| benchmark | 227,341 | +13.67% | 0 | - | 237 |
| oracle | 217,858 | +8.93% | 0 | - | 233 |
| intramonth | 217,592 | +8.80% | 0 | - | 235 |
| random_hold | 212,323 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,354 | +5.68% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,069 | +4.04% | 3 | 67% | 414 |
| intraweek | 206,950 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,425 | +2.71% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,847 | -0.58% | 1 | 100% | 255 |
| snake_abs_conv | 198,653 | -0.67% | 1 | 100% | 255 |
| snake_viper_wild | 197,912 | -1.04% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,285 | -3.36% | 18 | 39% | 3,056 |
| snake_anaconda | 192,465 | -3.77% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,918 | -13.04% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,544 (-4.23%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,530 | +0.68% |
| snake_viper_wild | +1,305 | +0.66% |
| snake_viper_tick | +1,222 | +0.64% |
| benchmark_smallcap | +908 | +0.44% |
| oracle | +605 | +0.28% |
| snake_abs_exit | +588 | +0.28% |
| intramonth | +463 | +0.21% |
| unified | +303 | +0.13% |
| snake_anaconda | +217 | +0.11% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -158 | -0.08% |
| snake_abs_conv | -160 | -0.08% |
| snake_abs_exit_conv | -326 | -0.16% |
| gold | -526 | -0.30% |
| random_hold | -590 | -0.28% |
| intraweek | -600 | -0.29% |

Average per day so far: unified Rs +590, benchmark Rs +558, oracle Rs +364, intramonth Rs +359, random_hold Rs +251, snake_abs_exit Rs +247, snake_abs_exit_conv Rs +175, intraweek Rs +142, benchmark_smallcap Rs +121, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -25, snake_abs_conv Rs -29, snake_viper_wild Rs -51, snake_anaconda Rs -171, snake_viper_tick Rs -177, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.