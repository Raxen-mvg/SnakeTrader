# Paper trading report

Updated 2026-12-01 15:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,114 | +13.56% | 0 | - | 236 |
| benchmark | 226,775 | +13.39% | 0 | - | 237 |
| intramonth | 214,380 | +7.19% | 0 | - | 235 |
| oracle | 213,003 | +6.50% | 0 | - | 233 |
| random_hold | 212,078 | +6.04% | 15 | 73% | 1,219 |
| intraweek | 209,212 | +4.61% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,859 | +3.93% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,146 | +3.57% | 3 | 67% | 385 |
| nifty_calls | 205,205 | +2.60% | 3 | 33% | 231 |
| benchmark_smallcap | 204,932 | +2.47% | 0 | - | 237 |
| snake_abs | 200,931 | +0.47% | 1 | 100% | 255 |
| snake_abs_conv | 200,727 | +0.36% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,877 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,161 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,530 | -3.73% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,002 | -15.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,358 (-4.82%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,246 | +2.17% |
| snake_viper_tick | +4,168 | +2.18% |
| snake_abs_exit | +3,860 | +1.89% |
| snake_abs | +2,083 | +1.05% |
| snake_abs_conv | +2,065 | +1.04% |
| snake_abs_exit_conv | +1,964 | +0.96% |
| benchmark_smallcap | +1,794 | +0.88% |
| random_hold | +1,538 | +0.73% |
| intraweek | +1,468 | +0.71% |
| snake_anaconda | +1,120 | +0.58% |
| intramonth | +980 | +0.46% |
| unified | +948 | +0.42% |
| gold | +608 | +0.36% |
| oracle | +406 | +0.19% |
| benchmark | +245 | +0.11% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -2,311 | -1.11% |

Average per day so far: unified Rs +616, benchmark Rs +609, intramonth Rs +327, oracle Rs +296, random_hold Rs +274, intraweek Rs +209, snake_abs_exit Rs +192, snake_abs_exit_conv Rs +174, benchmark_smallcap Rs +123, nifty_calls Rs +118, snake_abs Rs +22, snake_abs_conv Rs +18, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -147, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -704

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.