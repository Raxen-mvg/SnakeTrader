# Paper trading report

Updated 2026-12-07 12:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,101 | +14.05% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| oracle | 216,790 | +8.39% | 0 | - | 233 |
| intramonth | 216,623 | +8.31% | 0 | - | 235 |
| random_hold | 212,145 | +6.07% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,820 | +4.91% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,026 | +4.01% | 3 | 67% | 414 |
| intraweek | 207,067 | +3.53% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,338 | +2.17% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,444 | -0.28% | 1 | 100% | 255 |
| snake_abs_conv | 199,253 | -0.37% | 1 | 100% | 255 |
| snake_viper_wild | 195,851 | -2.07% | 19 | 42% | 3,269 |
| snake_anaconda | 192,067 | -3.97% | 3 | 33% | 374 |
| snake_viper_tick | 191,364 | -4.32% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,573 | -13.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,835 (-4.58%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,948 | +2.94% |
| oracle | +3,535 | +1.66% |
| random_hold | +1,177 | +0.56% |
| unified | +934 | +0.41% |
| benchmark_smallcap | +549 | +0.27% |
| intramonth | +535 | +0.25% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -615 | -0.30% |
| snake_anaconda | -1,569 | -0.81% |
| snake_abs | -2,148 | -1.06% |
| snake_abs_conv | -2,152 | -1.07% |
| snake_viper_tick | -2,285 | -1.18% |
| snake_viper_wild | -2,386 | -1.20% |
| snake_abs_exit_conv | -2,595 | -1.23% |
| snake_abs_exit | -2,993 | -1.41% |

Average per day so far: unified Rs +585, benchmark Rs +520, oracle Rs +350, intramonth Rs +346, random_hold Rs +253, snake_abs_exit Rs +218, snake_abs_exit_conv Rs +178, intraweek Rs +147, benchmark_smallcap Rs +99, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -17, snake_viper_wild Rs -104, snake_anaconda Rs -184, nifty_calls Rs -220, snake_viper_tick Rs -233, snake_nonews Rs -241, snake Rs -258, gold Rs -551

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.