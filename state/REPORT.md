# Paper trading report

Updated 2026-11-30 12:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,975 | +12.99% | 0 | - | 236 |
| benchmark | 225,719 | +12.86% | 0 | - | 237 |
| intramonth | 213,209 | +6.60% | 0 | - | 235 |
| oracle | 212,300 | +6.15% | 0 | - | 233 |
| random_hold | 210,630 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 207,253 | +3.63% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,768 | +2.88% | 2 | 50% | 345 |
| snake_abs_exit | 205,246 | +2.62% | 2 | 50% | 345 |
| nifty_calls | 203,649 | +1.82% | 3 | 33% | 231 |
| benchmark_smallcap | 203,149 | +1.57% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,795 | -0.10% | 1 | 100% | 255 |
| snake_abs_conv | 199,619 | -0.19% | 1 | 100% | 255 |
| snake_viper_wild | 195,760 | -2.12% | 17 | 47% | 2,973 |
| snake_anaconda | 192,621 | -3.69% | 3 | 33% | 374 |
| snake_viper_tick | 191,127 | -4.44% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,430 | -15.29% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,665 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,905 | +1.51% |
| unified | +2,510 | +1.12% |
| benchmark | +2,280 | +1.02% |
| intramonth | +2,047 | +0.97% |
| nifty_calls | +1,813 | +0.90% |
| benchmark_smallcap | +1,704 | +0.85% |
| snake_viper_tick | +1,549 | +0.82% |
| snake_abs_exit | +953 | +0.47% |
| oracle | +700 | +0.33% |
| snake_abs_conv | +106 | +0.05% |
| snake_abs | +91 | +0.04% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -403 | -0.21% |
| intraweek | -643 | -0.31% |
| random_hold | -736 | -0.35% |
| snake_abs_exit_conv | -767 | -0.37% |
| gold | -1,200 | -0.70% |

Average per day so far: unified Rs +604, benchmark Rs +598, intramonth Rs +307, oracle Rs +286, random_hold Rs +247, intraweek Rs +169, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +131, nifty_calls Rs +85, benchmark_smallcap Rs +81, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -5, snake_abs_conv Rs -10, snake_viper_wild Rs -121, snake_anaconda Rs -194, snake_nonews Rs -270, snake_viper_tick Rs -277, snake Rs -289, gold Rs -711

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.