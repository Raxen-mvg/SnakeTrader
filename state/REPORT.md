# Paper trading report

Updated 2026-11-30 11:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,047 | +13.02% | 0 | - | 236 |
| benchmark | 225,352 | +12.68% | 0 | - | 237 |
| intramonth | 213,405 | +6.70% | 0 | - | 235 |
| oracle | 212,137 | +6.07% | 0 | - | 233 |
| random_hold | 210,486 | +5.24% | 14 | 71% | 1,093 |
| intraweek | 206,648 | +3.32% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,704 | +2.85% | 2 | 50% | 345 |
| snake_abs_exit | 205,071 | +2.54% | 2 | 50% | 345 |
| benchmark_smallcap | 203,082 | +1.54% | 0 | - | 237 |
| nifty_calls | 201,817 | +0.91% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,634 | -0.18% | 1 | 100% | 255 |
| snake_abs_conv | 199,450 | -0.28% | 1 | 100% | 255 |
| snake_viper_wild | 196,199 | -1.90% | 17 | 47% | 2,973 |
| snake_anaconda | 192,400 | -3.80% | 3 | 33% | 374 |
| snake_viper_tick | 191,558 | -4.22% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,397 | -15.30% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,588 (-5.21%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,344 | +1.73% |
| unified | +2,582 | +1.16% |
| intramonth | +2,244 | +1.06% |
| snake_viper_tick | +1,980 | +1.04% |
| benchmark | +1,912 | +0.86% |
| benchmark_smallcap | +1,637 | +0.81% |
| snake_abs_exit | +777 | +0.38% |
| oracle | +537 | +0.25% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | -19 | -0.01% |
| snake_abs_conv | -63 | -0.03% |
| snake_abs | -70 | -0.04% |
| snake_anaconda | -625 | -0.32% |
| snake_abs_exit_conv | -831 | -0.40% |
| random_hold | -880 | -0.42% |
| gold | -1,233 | -0.72% |
| intraweek | -1,247 | -0.60% |

Average per day so far: unified Rs +606, benchmark Rs +590, intramonth Rs +312, oracle Rs +282, random_hold Rs +244, intraweek Rs +155, snake_abs_exit_conv Rs +143, snake_abs_exit Rs +127, benchmark_smallcap Rs +79, nifty_calls Rs +42, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -9, snake_abs_conv Rs -14, snake_viper_wild Rs -109, snake_anaconda Rs -200, snake_viper_tick Rs -264, snake_nonews Rs -270, snake Rs -289, gold Rs -712

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.