# Paper trading report

Updated 2026-12-01 09:21 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,308 | +13.15% | 0 | - | 237 |
| unified | 225,881 | +12.94% | 0 | - | 236 |
| intramonth | 213,311 | +6.66% | 0 | - | 235 |
| oracle | 212,573 | +6.29% | 0 | - | 233 |
| random_hold | 211,077 | +5.54% | 14 | 71% | 1,093 |
| intraweek | 207,490 | +3.75% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,074 | +3.04% | 2 | 50% | 345 |
| snake_abs_exit | 205,657 | +2.83% | 2 | 50% | 345 |
| nifty_calls | 204,610 | +2.31% | 3 | 33% | 231 |
| benchmark_smallcap | 204,584 | +2.29% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,834 | -0.08% | 1 | 100% | 255 |
| snake_abs_conv | 199,643 | -0.18% | 1 | 100% | 255 |
| snake_viper_wild | 198,816 | -0.59% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,143 | -2.93% | 16 | 44% | 2,768 |
| snake_anaconda | 192,158 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,668 | -16.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,545 (-5.23%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,186 | +1.63% |
| snake_viper_tick | +3,150 | +1.65% |
| snake_abs_exit | +1,658 | +0.81% |
| benchmark_smallcap | +1,446 | +0.71% |
| snake_abs | +986 | +0.50% |
| snake_abs_conv | +980 | +0.49% |
| snake_abs_exit_conv | +891 | +0.43% |
| snake_anaconda | +748 | +0.39% |
| random_hold | +538 | +0.26% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -23 | -0.01% |
| intramonth | -89 | -0.04% |
| benchmark | -222 | -0.10% |
| intraweek | -253 | -0.12% |
| unified | -285 | -0.13% |
| gold | -1,726 | -1.02% |
| nifty_calls | -2,907 | -1.40% |

Average per day so far: benchmark Rs +598, unified Rs +588, intramonth Rs +303, oracle Rs +286, random_hold Rs +252, intraweek Rs +170, snake_abs_exit_conv Rs +148, snake_abs_exit Rs +138, benchmark_smallcap Rs +115, nifty_calls Rs +105, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -4, snake_abs_conv Rs -9, snake_viper_wild Rs -33, snake_viper_tick Rs -177, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -758

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.