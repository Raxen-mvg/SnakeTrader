# Paper trading report

Updated 2026-11-30 13:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,331 | +13.16% | 0 | - | 237 |
| unified | 225,807 | +12.90% | 0 | - | 236 |
| intramonth | 213,032 | +6.52% | 0 | - | 235 |
| oracle | 212,295 | +6.15% | 0 | - | 233 |
| random_hold | 210,605 | +5.30% | 14 | 71% | 1,093 |
| intraweek | 207,396 | +3.70% | 45 | 51% | 4,937 |
| nifty_calls | 207,015 | +3.51% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,569 | +2.79% | 2 | 50% | 345 |
| snake_abs_exit | 204,561 | +2.28% | 2 | 50% | 345 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,384 | -0.31% | 1 | 100% | 255 |
| snake_abs_conv | 199,199 | -0.40% | 1 | 100% | 255 |
| snake_viper_wild | 195,096 | -2.45% | 17 | 47% | 2,973 |
| snake_anaconda | 191,873 | -4.06% | 3 | 33% | 374 |
| snake_viper_tick | 190,478 | -4.76% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,035 | -15.48% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,569 (-5.22%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,179 | +2.57% |
| benchmark | +2,892 | +1.29% |
| unified | +2,341 | +1.05% |
| snake_viper_wild | +2,241 | +1.16% |
| intramonth | +1,870 | +0.89% |
| benchmark_smallcap | +1,827 | +0.91% |
| snake_viper_tick | +900 | +0.47% |
| oracle | +695 | +0.33% |
| snake_abs_exit | +267 | +0.13% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -314 | -0.16% |
| snake_abs | -319 | -0.16% |
| intraweek | -500 | -0.24% |
| random_hold | -761 | -0.36% |
| snake_abs_exit_conv | -966 | -0.47% |
| snake_anaconda | -1,151 | -0.60% |
| gold | -1,595 | -0.94% |

Average per day so far: benchmark Rs +612, unified Rs +600, intramonth Rs +303, oracle Rs +286, random_hold Rs +247, intraweek Rs +172, nifty_calls Rs +163, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +114, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -15, snake_abs_conv Rs -20, snake_viper_wild Rs -140, snake_anaconda Rs -214, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -720

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.