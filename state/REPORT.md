# Paper trading report

Updated 2026-12-01 12:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,515 | +13.26% | 0 | - | 237 |
| unified | 226,077 | +13.04% | 0 | - | 236 |
| intramonth | 213,038 | +6.52% | 0 | - | 235 |
| oracle | 212,562 | +6.28% | 0 | - | 233 |
| random_hold | 211,448 | +5.72% | 15 | 73% | 1,219 |
| intraweek | 208,683 | +4.34% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,418 | +3.71% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,882 | +3.44% | 3 | 67% | 385 |
| nifty_calls | 205,053 | +2.53% | 3 | 33% | 231 |
| benchmark_smallcap | 204,652 | +2.33% | 0 | - | 237 |
| snake_abs | 200,213 | +0.11% | 1 | 100% | 255 |
| snake_abs_conv | 200,017 | +0.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,896 | -0.05% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,186 | -2.41% | 16 | 44% | 2,768 |
| snake_anaconda | 192,279 | -3.86% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,786 | -16.11% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,735 (-5.13%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,266 | +2.18% |
| snake_viper_tick | +4,193 | +2.19% |
| snake_abs_exit | +3,420 | +1.68% |
| snake_abs_exit_conv | +1,700 | +0.83% |
| benchmark_smallcap | +1,513 | +0.74% |
| snake_abs | +1,365 | +0.69% |
| snake_abs_conv | +1,355 | +0.68% |
| intraweek | +940 | +0.45% |
| random_hold | +908 | +0.43% |
| snake_anaconda | +869 | +0.45% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -15 | -0.01% |
| oracle | -35 | -0.02% |
| unified | -89 | -0.04% |
| intramonth | -362 | -0.17% |
| gold | -608 | -0.36% |
| nifty_calls | -2,463 | -1.19% |

Average per day so far: benchmark Rs +603, unified Rs +593, intramonth Rs +296, oracle Rs +286, random_hold Rs +260, intraweek Rs +197, snake_abs_exit Rs +181, snake_abs_exit_conv Rs +168, benchmark_smallcap Rs +116, nifty_calls Rs +115, snake_abs Rs +5, snake_abs_conv Rs +0, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -146, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -732

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.