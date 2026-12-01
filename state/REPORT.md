# Paper trading report

Updated 2026-12-01 12:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,576 | +13.29% | 0 | - | 237 |
| unified | 226,007 | +13.00% | 0 | - | 236 |
| intramonth | 213,011 | +6.51% | 0 | - | 235 |
| oracle | 212,571 | +6.29% | 0 | - | 233 |
| random_hold | 211,457 | +5.73% | 15 | 73% | 1,219 |
| intraweek | 208,675 | +4.34% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,275 | +3.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,754 | +3.38% | 3 | 67% | 385 |
| nifty_calls | 205,640 | +2.82% | 3 | 33% | 231 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| snake_abs | 200,096 | +0.05% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,901 | -0.05% | 1 | 100% | 255 |
| snake_viper_wild | 199,858 | -0.07% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,148 | -2.43% | 16 | 44% | 2,768 |
| snake_anaconda | 192,163 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,704 | -16.15% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,764 (-5.12%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,227 | +2.16% |
| snake_viper_tick | +4,155 | +2.18% |
| snake_abs_exit | +3,276 | +1.61% |
| snake_abs_exit_conv | +1,572 | +0.77% |
| benchmark_smallcap | +1,502 | +0.74% |
| snake_abs | +1,249 | +0.63% |
| snake_abs_conv | +1,238 | +0.62% |
| intraweek | +932 | +0.45% |
| random_hold | +918 | +0.44% |
| snake_anaconda | +753 | +0.39% |
| benchmark | +46 | +0.02% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| oracle | -26 | -0.01% |
| unified | -159 | -0.07% |
| intramonth | -388 | -0.18% |
| gold | -690 | -0.41% |
| nifty_calls | -1,876 | -0.90% |

Average per day so far: benchmark Rs +604, unified Rs +591, intramonth Rs +296, oracle Rs +286, random_hold Rs +260, intraweek Rs +197, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +165, nifty_calls Rs +128, benchmark_smallcap Rs +116, snake_abs Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -2, snake_viper_wild Rs -4, snake_viper_tick Rs -147, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -734

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.