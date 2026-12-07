# Paper trading report

Updated 2026-12-07 13:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,240 | +14.12% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| oracle | 216,857 | +8.43% | 0 | - | 233 |
| intramonth | 216,746 | +8.37% | 0 | - | 235 |
| random_hold | 212,343 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,928 | +4.96% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,880 | +3.94% | 3 | 67% | 414 |
| intraweek | 206,981 | +3.49% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,293 | +2.15% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,582 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,393 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 194,799 | -2.60% | 19 | 42% | 3,269 |
| snake_anaconda | 192,161 | -3.92% | 3 | 33% | 374 |
| snake_viper_tick | 190,333 | -4.83% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,924 (-4.54%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,064 | +3.00% |
| oracle | +3,602 | +1.69% |
| random_hold | +1,376 | +0.65% |
| unified | +1,073 | +0.47% |
| intramonth | +658 | +0.30% |
| benchmark_smallcap | +504 | +0.25% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -701 | -0.34% |
| snake_anaconda | -1,475 | -0.76% |
| snake_abs | -2,010 | -1.00% |
| snake_abs_conv | -2,012 | -1.00% |
| snake_abs_exit_conv | -2,740 | -1.30% |
| snake_abs_exit | -2,885 | -1.36% |
| snake_viper_tick | -3,316 | -1.71% |
| snake_viper_wild | -3,439 | -1.74% |

Average per day so far: unified Rs +588, benchmark Rs +520, oracle Rs +351, intramonth Rs +349, random_hold Rs +257, snake_abs_exit Rs +221, snake_abs_exit_conv Rs +175, intraweek Rs +145, benchmark_smallcap Rs +98, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_viper_wild Rs -130, snake_anaconda Rs -182, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, snake_viper_tick Rs -261, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.