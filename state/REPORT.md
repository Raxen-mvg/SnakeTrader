# Paper trading report

Updated 2026-12-04 13:34 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,146 | +13.57% | 0 | - | 236 |
| benchmark | 224,694 | +12.35% | 0 | - | 237 |
| intramonth | 215,851 | +7.93% | 0 | - | 235 |
| snake_abs_exit | 213,610 | +6.80% | 2 | 50% | 345 |
| oracle | 212,713 | +6.36% | 0 | - | 233 |
| random_hold | 211,348 | +5.67% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,986 | +5.49% | 3 | 67% | 414 |
| intraweek | 207,419 | +3.71% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,869 | +1.44% | 0 | - | 237 |
| snake_abs | 202,076 | +1.04% | 1 | 100% | 255 |
| snake_abs_conv | 201,894 | +0.95% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,785 | -1.11% | 19 | 42% | 3,269 |
| snake_anaconda | 194,604 | -2.70% | 3 | 33% | 374 |
| snake_viper_tick | 193,185 | -3.41% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,526 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,423 (-5.29%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,294 | +2.54% |
| snake_abs_exit_conv | +3,550 | +1.71% |
| snake_anaconda | +2,716 | +1.42% |
| snake_abs_conv | +1,923 | +0.96% |
| snake_abs | +1,901 | +0.95% |
| benchmark | +734 | +0.33% |
| oracle | +723 | +0.34% |
| random_hold | +396 | +0.19% |
| unified | +305 | +0.13% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -175 | -0.08% |
| intraweek | -384 | -0.18% |
| benchmark_smallcap | -1,435 | -0.70% |
| gold | -1,858 | -1.09% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,344 | -2.20% |
| snake_viper_wild | -4,483 | -2.22% |

Average per day so far: unified Rs +578, benchmark Rs +525, intramonth Rs +337, snake_abs_exit Rs +309, oracle Rs +270, snake_abs_exit_conv Rs +250, random_hold Rs +241, intraweek Rs +158, benchmark_smallcap Rs +67, snake_abs Rs +46, snake_abs_conv Rs +43, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -57, snake_anaconda Rs -128, snake_viper_tick Rs -189, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -670

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.