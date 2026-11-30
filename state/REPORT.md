# Paper trading report

Updated 2026-11-30 10:45 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,273 | +13.14% | 0 | - | 236 |
| benchmark | 225,275 | +12.64% | 0 | - | 237 |
| intramonth | 213,895 | +6.95% | 0 | - | 235 |
| oracle | 212,720 | +6.36% | 0 | - | 233 |
| random_hold | 210,735 | +5.37% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,312 | +4.66% | 2 | 50% | 345 |
| snake_abs_exit | 208,102 | +4.05% | 2 | 50% | 345 |
| intraweek | 207,062 | +3.53% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| snake_abs | 202,647 | +1.32% | 1 | 100% | 255 |
| snake_abs_conv | 202,501 | +1.25% | 1 | 100% | 255 |
| nifty_calls | 201,424 | +0.71% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,854 | -1.57% | 17 | 47% | 2,973 |
| snake_anaconda | 195,421 | -2.29% | 3 | 33% | 374 |
| snake_viper_tick | 192,200 | -3.90% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,939 | -15.03% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,259 (-4.87%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,999 | +2.07% |
| snake_abs_exit | +3,808 | +1.86% |
| snake_abs_conv | +2,987 | +1.50% |
| snake_abs | +2,944 | +1.47% |
| unified | +2,808 | +1.26% |
| snake_abs_exit_conv | +2,777 | +1.34% |
| intramonth | +2,734 | +1.29% |
| snake_viper_tick | +2,622 | +1.38% |
| snake_anaconda | +2,396 | +1.24% |
| benchmark | +1,836 | +0.82% |
| benchmark_smallcap | +1,782 | +0.89% |
| oracle | +1,120 | +0.53% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -412 | -0.20% |
| random_hold | -631 | -0.30% |
| gold | -690 | -0.41% |
| intraweek | -833 | -0.40% |

Average per day so far: unified Rs +611, benchmark Rs +588, intramonth Rs +323, oracle Rs +296, random_hold Rs +250, snake_abs_exit_conv Rs +233, snake_abs_exit Rs +203, intraweek Rs +164, benchmark_smallcap Rs +83, snake_abs Rs +65, snake_abs_conv Rs +63, nifty_calls Rs +33, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -90, snake_anaconda Rs -121, snake_viper_tick Rs -244, snake_nonews Rs -270, snake Rs -289, gold Rs -699

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.