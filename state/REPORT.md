# Paper trading report

Updated 2026-11-30 12:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,025 | +13.01% | 0 | - | 237 |
| unified | 225,573 | +12.79% | 0 | - | 236 |
| intramonth | 212,843 | +6.42% | 0 | - | 235 |
| oracle | 212,739 | +6.37% | 0 | - | 233 |
| random_hold | 210,641 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 207,304 | +3.65% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,476 | +2.74% | 2 | 50% | 345 |
| nifty_calls | 205,171 | +2.59% | 3 | 33% | 231 |
| snake_abs_exit | 204,763 | +2.38% | 2 | 50% | 345 |
| benchmark_smallcap | 203,161 | +1.58% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,414 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,233 | -0.38% | 1 | 100% | 255 |
| snake_viper_wild | 197,512 | -1.24% | 17 | 47% | 2,973 |
| snake_viper_tick | 192,822 | -3.59% | 16 | 44% | 2,768 |
| snake_anaconda | 192,531 | -3.73% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,381 | -15.31% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,592 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,657 | +2.42% |
| nifty_calls | +3,335 | +1.65% |
| snake_viper_tick | +3,244 | +1.71% |
| benchmark | +2,586 | +1.16% |
| unified | +2,108 | +0.94% |
| benchmark_smallcap | +1,715 | +0.85% |
| intramonth | +1,682 | +0.80% |
| oracle | +1,139 | +0.54% |
| snake_abs_exit | +470 | +0.23% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -281 | -0.14% |
| snake_abs | -290 | -0.14% |
| snake_anaconda | -494 | -0.26% |
| intraweek | -592 | -0.28% |
| random_hold | -724 | -0.34% |
| snake_abs_exit_conv | -1,060 | -0.51% |
| gold | -1,249 | -0.73% |

Average per day so far: benchmark Rs +605, unified Rs +595, intramonth Rs +299, oracle Rs +296, random_hold Rs +247, intraweek Rs +170, snake_abs_exit_conv Rs +137, nifty_calls Rs +120, snake_abs_exit Rs +119, benchmark_smallcap Rs +81, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -14, snake_abs_conv Rs -19, snake_viper_wild Rs -71, snake_anaconda Rs -197, snake_viper_tick Rs -224, snake_nonews Rs -270, snake Rs -289, gold Rs -712

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.