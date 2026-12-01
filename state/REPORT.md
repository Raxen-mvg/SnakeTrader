# Paper trading report

Updated 2026-12-01 13:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,346 | +13.17% | 0 | - | 237 |
| unified | 226,334 | +13.17% | 0 | - | 236 |
| intramonth | 213,336 | +6.67% | 0 | - | 235 |
| oracle | 212,458 | +6.23% | 0 | - | 233 |
| random_hold | 211,253 | +5.63% | 15 | 73% | 1,219 |
| intraweek | 208,955 | +4.48% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,798 | +3.90% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,423 | +3.71% | 3 | 67% | 385 |
| benchmark_smallcap | 204,618 | +2.31% | 0 | - | 237 |
| nifty_calls | 202,942 | +1.47% | 3 | 33% | 231 |
| snake_abs | 200,920 | +0.46% | 1 | 100% | 255 |
| snake_abs_conv | 200,731 | +0.36% | 1 | 100% | 255 |
| snake_viper_wild | 200,124 | +0.06% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,410 | -2.29% | 16 | 44% | 2,768 |
| snake_anaconda | 192,975 | -3.51% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,148 | -15.93% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,640 (-5.18%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,494 | +2.30% |
| snake_viper_tick | +4,417 | +2.31% |
| snake_abs_exit | +3,799 | +1.86% |
| snake_abs_exit_conv | +2,240 | +1.09% |
| snake_abs | +2,073 | +1.04% |
| snake_abs_conv | +2,068 | +1.04% |
| snake_anaconda | +1,565 | +0.82% |
| benchmark_smallcap | +1,480 | +0.73% |
| intraweek | +1,211 | +0.58% |
| random_hold | +714 | +0.34% |
| unified | +168 | +0.07% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -64 | -0.03% |
| oracle | -139 | -0.07% |
| benchmark | -184 | -0.08% |
| gold | -247 | -0.15% |
| nifty_calls | -4,574 | -2.20% |

Average per day so far: benchmark Rs +599, unified Rs +598, intramonth Rs +303, oracle Rs +283, random_hold Rs +256, intraweek Rs +204, snake_abs_exit Rs +190, snake_abs_exit_conv Rs +181, benchmark_smallcap Rs +115, nifty_calls Rs +67, snake_abs Rs +22, snake_abs_conv Rs +18, snake_viper_wild Rs +3, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -139, snake_anaconda Rs -180, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.