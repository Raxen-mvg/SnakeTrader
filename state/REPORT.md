# Paper trading report

Updated 2026-11-30 12:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,046 | +13.02% | 0 | - | 236 |
| benchmark | 225,635 | +12.82% | 0 | - | 237 |
| intramonth | 213,374 | +6.69% | 0 | - | 235 |
| oracle | 212,212 | +6.11% | 0 | - | 233 |
| random_hold | 210,794 | +5.40% | 14 | 71% | 1,093 |
| intraweek | 207,091 | +3.54% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,625 | +2.81% | 2 | 50% | 345 |
| snake_abs_exit | 205,173 | +2.59% | 2 | 50% | 345 |
| nifty_calls | 203,218 | +1.61% | 3 | 33% | 231 |
| benchmark_smallcap | 203,060 | +1.53% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,533 | -0.23% | 1 | 100% | 255 |
| snake_abs_conv | 199,352 | -0.32% | 1 | 100% | 255 |
| snake_viper_wild | 195,935 | -2.03% | 17 | 47% | 2,973 |
| snake_anaconda | 192,302 | -3.85% | 3 | 33% | 374 |
| snake_viper_tick | 191,300 | -4.35% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,167 | -15.42% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,666 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,080 | +1.60% |
| unified | +2,581 | +1.16% |
| intramonth | +2,213 | +1.05% |
| benchmark | +2,196 | +0.98% |
| snake_viper_tick | +1,722 | +0.91% |
| benchmark_smallcap | +1,614 | +0.80% |
| nifty_calls | +1,382 | +0.69% |
| snake_abs_exit | +879 | +0.43% |
| oracle | +612 | +0.29% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -161 | -0.08% |
| snake_abs | -170 | -0.09% |
| random_hold | -572 | -0.27% |
| snake_anaconda | -723 | -0.37% |
| intraweek | -805 | -0.39% |
| snake_abs_exit_conv | -910 | -0.44% |
| gold | -1,463 | -0.86% |

Average per day so far: unified Rs +606, benchmark Rs +596, intramonth Rs +311, oracle Rs +284, random_hold Rs +251, intraweek Rs +165, snake_abs_exit_conv Rs +141, snake_abs_exit Rs +129, benchmark_smallcap Rs +78, nifty_calls Rs +75, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -11, snake_abs_conv Rs -16, snake_viper_wild Rs -116, snake_anaconda Rs -203, snake_nonews Rs -270, snake_viper_tick Rs -272, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.