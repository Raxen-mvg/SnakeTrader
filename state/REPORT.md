# Paper trading report

Updated 2026-11-30 09:44 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,156 | +13.08% | 0 | - | 236 |
| benchmark | 225,505 | +12.75% | 0 | - | 237 |
| oracle | 213,815 | +6.91% | 0 | - | 233 |
| intramonth | 213,591 | +6.80% | 0 | - | 235 |
| random_hold | 211,579 | +5.79% | 14 | 71% | 1,093 |
| intraweek | 208,359 | +4.18% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,331 | +3.67% | 2 | 50% | 345 |
| snake_abs_exit | 206,359 | +3.18% | 2 | 50% | 345 |
| benchmark_smallcap | 203,620 | +1.81% | 0 | - | 237 |
| nifty_calls | 201,933 | +0.97% | 3 | 33% | 231 |
| snake_abs | 201,264 | +0.63% | 1 | 100% | 255 |
| snake_abs_conv | 201,088 | +0.54% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,881 | -1.06% | 17 | 47% | 2,973 |
| snake_anaconda | 194,673 | -2.66% | 3 | 33% | 374 |
| snake_viper_tick | 193,175 | -3.41% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,055 | -14.97% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,453 (-4.77%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +5,026 | +2.61% |
| snake_viper_tick | +3,597 | +1.90% |
| unified | +2,690 | +1.20% |
| intramonth | +2,430 | +1.15% |
| oracle | +2,215 | +1.05% |
| benchmark_smallcap | +2,175 | +1.08% |
| benchmark | +2,066 | +0.92% |
| snake_abs_exit | +2,065 | +1.01% |
| snake_anaconda | +1,648 | +0.85% |
| snake_abs_conv | +1,575 | +0.79% |
| snake_abs | +1,560 | +0.78% |
| snake_abs_exit_conv | +796 | +0.39% |
| intraweek | +463 | +0.22% |
| random_hold | +213 | +0.10% |
| nifty_calls | +97 | +0.05% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -575 | -0.34% |

Average per day so far: unified Rs +608, benchmark Rs +593, oracle Rs +321, intramonth Rs +316, random_hold Rs +269, intraweek Rs +194, snake_abs_exit_conv Rs +183, snake_abs_exit Rs +159, benchmark_smallcap Rs +93, nifty_calls Rs +45, snake_abs Rs +31, snake_abs_conv Rs +27, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -61, snake_anaconda Rs -140, snake_viper_tick Rs -213, snake_nonews Rs -270, snake Rs -289, gold Rs -696

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.