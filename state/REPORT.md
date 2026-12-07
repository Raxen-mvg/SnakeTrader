# Paper trading report

Updated 2026-12-07 11:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,357 | +14.18% | 0 | - | 236 |
| benchmark | 224,931 | +12.47% | 0 | - | 237 |
| intramonth | 216,709 | +8.36% | 0 | - | 235 |
| oracle | 216,348 | +8.17% | 0 | - | 233 |
| random_hold | 212,836 | +6.42% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,187 | +5.09% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,924 | +3.96% | 3 | 67% | 414 |
| intraweek | 207,292 | +3.65% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,979 | +1.99% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,106 | -0.45% | 1 | 100% | 255 |
| snake_abs_conv | 198,926 | -0.54% | 1 | 100% | 255 |
| snake_viper_wild | 195,493 | -2.25% | 19 | 42% | 3,269 |
| snake_anaconda | 192,199 | -3.90% | 3 | 33% | 374 |
| snake_viper_tick | 190,993 | -4.50% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,293 | -13.35% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,869 (-4.57%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,669 | +2.77% |
| oracle | +3,093 | +1.45% |
| random_hold | +1,869 | +0.89% |
| unified | +1,189 | +0.52% |
| intramonth | +622 | +0.29% |
| benchmark_smallcap | +191 | +0.09% |
| benchmark | +8 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -390 | -0.19% |
| snake_anaconda | -1,437 | -0.74% |
| snake_abs_conv | -2,479 | -1.23% |
| snake_abs | -2,486 | -1.23% |
| snake_abs_exit | -2,626 | -1.23% |
| snake_viper_tick | -2,656 | -1.37% |
| snake_abs_exit_conv | -2,697 | -1.28% |
| snake_viper_wild | -2,745 | -1.39% |

Average per day so far: unified Rs +591, benchmark Rs +519, intramonth Rs +348, oracle Rs +341, random_hold Rs +267, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +176, intraweek Rs +152, benchmark_smallcap Rs +90, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -19, snake_abs_conv Rs -24, snake_viper_wild Rs -113, snake_anaconda Rs -181, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -243, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.