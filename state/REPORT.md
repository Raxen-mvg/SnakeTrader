# Paper trading report

Updated 2026-11-30 11:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,051 | +13.03% | 0 | - | 236 |
| benchmark | 225,390 | +12.70% | 0 | - | 237 |
| intramonth | 213,461 | +6.73% | 0 | - | 235 |
| oracle | 212,186 | +6.09% | 0 | - | 233 |
| random_hold | 210,484 | +5.24% | 14 | 71% | 1,093 |
| intraweek | 206,642 | +3.32% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,417 | +3.21% | 2 | 50% | 345 |
| snake_abs_exit | 205,811 | +2.90% | 2 | 50% | 345 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| nifty_calls | 202,121 | +1.06% | 3 | 33% | 231 |
| snake_abs | 200,341 | +0.17% | 1 | 100% | 255 |
| snake_abs_conv | 200,162 | +0.08% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,199 | -1.90% | 17 | 47% | 2,973 |
| snake_anaconda | 193,099 | -3.45% | 3 | 33% | 374 |
| snake_viper_tick | 191,558 | -4.22% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,397 | -15.30% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,704 (-5.15%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,344 | +1.73% |
| unified | +2,585 | +1.16% |
| intramonth | +2,299 | +1.09% |
| snake_viper_tick | +1,980 | +1.04% |
| benchmark | +1,951 | +0.87% |
| benchmark_smallcap | +1,782 | +0.89% |
| snake_abs_exit | +1,517 | +0.74% |
| snake_abs_conv | +649 | +0.33% |
| snake_abs | +637 | +0.32% |
| oracle | +586 | +0.28% |
| nifty_calls | +285 | +0.14% |
| snake_anaconda | +74 | +0.04% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit_conv | -118 | -0.06% |
| random_hold | -882 | -0.42% |
| gold | -1,233 | -0.72% |
| intraweek | -1,254 | -0.60% |

Average per day so far: unified Rs +606, benchmark Rs +590, intramonth Rs +313, oracle Rs +283, random_hold Rs +244, snake_abs_exit_conv Rs +160, intraweek Rs +154, snake_abs_exit Rs +145, benchmark_smallcap Rs +83, nifty_calls Rs +49, snake_abs Rs +8, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -109, snake_anaconda Rs -182, snake_viper_tick Rs -264, snake_nonews Rs -270, snake Rs -289, gold Rs -712

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.