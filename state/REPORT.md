# Paper trading report

Updated 2026-11-30 12:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,062 | +13.03% | 0 | - | 236 |
| benchmark | 225,597 | +12.80% | 0 | - | 237 |
| intramonth | 213,425 | +6.71% | 0 | - | 235 |
| oracle | 212,255 | +6.13% | 0 | - | 233 |
| random_hold | 210,682 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 206,874 | +3.44% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,551 | +2.78% | 2 | 50% | 345 |
| snake_abs_exit | 205,049 | +2.52% | 2 | 50% | 345 |
| benchmark_smallcap | 203,217 | +1.61% | 0 | - | 237 |
| nifty_calls | 203,073 | +1.54% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,514 | -0.24% | 1 | 100% | 255 |
| snake_abs_conv | 199,331 | -0.34% | 1 | 100% | 255 |
| snake_viper_wild | 196,065 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 192,284 | -3.86% | 3 | 33% | 374 |
| snake_viper_tick | 191,427 | -4.29% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,101 | -15.45% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,657 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,210 | +1.66% |
| unified | +2,596 | +1.16% |
| intramonth | +2,264 | +1.07% |
| benchmark | +2,157 | +0.96% |
| snake_viper_tick | +1,849 | +0.97% |
| benchmark_smallcap | +1,771 | +0.88% |
| nifty_calls | +1,237 | +0.61% |
| snake_abs_exit | +755 | +0.37% |
| oracle | +655 | +0.31% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -182 | -0.09% |
| snake_abs | -190 | -0.10% |
| random_hold | -684 | -0.32% |
| snake_anaconda | -740 | -0.38% |
| snake_abs_exit_conv | -984 | -0.48% |
| intraweek | -1,021 | -0.49% |
| gold | -1,529 | -0.90% |

Average per day so far: unified Rs +606, benchmark Rs +595, intramonth Rs +312, oracle Rs +285, random_hold Rs +248, intraweek Rs +160, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +126, benchmark_smallcap Rs +82, nifty_calls Rs +71, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -12, snake_abs_conv Rs -17, snake_viper_wild Rs -112, snake_anaconda Rs -203, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.