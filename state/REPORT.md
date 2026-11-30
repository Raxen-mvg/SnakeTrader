# Paper trading report

Updated 2026-11-30 13:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,415 | +13.21% | 0 | - | 237 |
| unified | 225,812 | +12.91% | 0 | - | 236 |
| intramonth | 213,075 | +6.54% | 0 | - | 235 |
| oracle | 212,141 | +6.07% | 0 | - | 233 |
| random_hold | 210,636 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 207,430 | +3.71% | 45 | 51% | 4,937 |
| nifty_calls | 206,906 | +3.45% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,547 | +2.77% | 2 | 50% | 345 |
| snake_abs_exit | 204,639 | +2.32% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,426 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,243 | -0.38% | 1 | 100% | 255 |
| snake_viper_wild | 195,096 | -2.45% | 17 | 47% | 2,973 |
| snake_anaconda | 191,985 | -4.01% | 3 | 33% | 374 |
| snake_viper_tick | 190,478 | -4.76% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,101 | -15.45% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,565 (-5.22%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,070 | +2.51% |
| benchmark | +2,976 | +1.33% |
| unified | +2,347 | +1.05% |
| snake_viper_wild | +2,241 | +1.16% |
| intramonth | +1,913 | +0.91% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +900 | +0.47% |
| oracle | +541 | +0.26% |
| snake_abs_exit | +346 | +0.17% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -270 | -0.14% |
| snake_abs | -278 | -0.14% |
| intraweek | -465 | -0.22% |
| random_hold | -729 | -0.34% |
| snake_abs_exit_conv | -988 | -0.48% |
| snake_anaconda | -1,040 | -0.54% |
| gold | -1,529 | -0.90% |

Average per day so far: benchmark Rs +614, unified Rs +600, intramonth Rs +304, oracle Rs +282, random_hold Rs +247, intraweek Rs +173, nifty_calls Rs +161, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +116, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -14, snake_abs_conv Rs -19, snake_viper_wild Rs -140, snake_anaconda Rs -211, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.