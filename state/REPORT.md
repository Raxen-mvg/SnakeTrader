# Paper trading report

Updated 2026-12-01 10:03 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,716 | +13.36% | 0 | - | 236 |
| benchmark | 226,629 | +13.31% | 0 | - | 237 |
| intramonth | 213,897 | +6.95% | 0 | - | 235 |
| oracle | 213,010 | +6.50% | 0 | - | 233 |
| random_hold | 211,183 | +5.59% | 15 | 73% | 1,219 |
| intraweek | 208,219 | +4.11% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,516 | +3.26% | 3 | 67% | 385 |
| snake_abs_exit | 206,374 | +3.19% | 2 | 50% | 345 |
| nifty_calls | 205,367 | +2.68% | 3 | 33% | 231 |
| benchmark_smallcap | 204,865 | +2.43% | 0 | - | 237 |
| snake_abs | 200,294 | +0.15% | 1 | 100% | 255 |
| snake_abs_conv | 200,103 | +0.05% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,509 | -0.25% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,810 | -2.60% | 16 | 44% | 2,768 |
| snake_anaconda | 192,652 | -3.67% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,980 | -16.51% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,014 (-4.99%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,878 | +1.98% |
| snake_viper_tick | +3,817 | +2.00% |
| snake_abs_exit | +2,375 | +1.16% |
| benchmark_smallcap | +1,726 | +0.85% |
| snake_abs | +1,446 | +0.73% |
| snake_abs_conv | +1,440 | +0.72% |
| snake_abs_exit_conv | +1,334 | +0.65% |
| snake_anaconda | +1,241 | +0.65% |
| random_hold | +644 | +0.31% |
| unified | +550 | +0.24% |
| intramonth | +497 | +0.23% |
| intraweek | +476 | +0.23% |
| oracle | +413 | +0.19% |
| benchmark | +99 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,414 | -0.84% |
| nifty_calls | -2,149 | -1.04% |

Average per day so far: unified Rs +607, benchmark Rs +605, intramonth Rs +316, oracle Rs +296, random_hold Rs +254, intraweek Rs +187, snake_abs_exit_conv Rs +159, snake_abs_exit Rs +155, nifty_calls Rs +122, benchmark_smallcap Rs +122, snake_abs Rs +7, snake_abs_conv Rs +3, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -14, snake_viper_tick Rs -157, snake_anaconda Rs -188, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.