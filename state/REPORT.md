# Paper trading report

Updated 2026-11-30 10:39 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,518 | +13.26% | 0 | - | 236 |
| benchmark | 225,275 | +12.64% | 0 | - | 237 |
| intramonth | 214,029 | +7.01% | 0 | - | 235 |
| oracle | 212,742 | +6.37% | 0 | - | 233 |
| random_hold | 210,684 | +5.34% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,825 | +4.91% | 2 | 50% | 345 |
| snake_abs_exit | 208,894 | +4.45% | 2 | 50% | 345 |
| intraweek | 207,031 | +3.52% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| snake_abs | 203,108 | +1.55% | 1 | 100% | 255 |
| snake_abs_conv | 202,965 | +1.48% | 1 | 100% | 255 |
| nifty_calls | 201,372 | +0.69% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,416 | -1.29% | 17 | 47% | 2,973 |
| snake_anaconda | 195,900 | -2.05% | 3 | 33% | 374 |
| snake_viper_tick | 192,750 | -3.62% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,203 | -14.90% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,381 (-4.81%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,600 | +2.25% |
| snake_viper_wild | +4,561 | +2.37% |
| snake_abs_conv | +3,452 | +1.73% |
| snake_abs | +3,404 | +1.71% |
| snake_abs_exit_conv | +3,290 | +1.59% |
| snake_viper_tick | +3,172 | +1.67% |
| unified | +3,052 | +1.37% |
| snake_anaconda | +2,876 | +1.49% |
| intramonth | +2,867 | +1.36% |
| benchmark | +1,836 | +0.82% |
| benchmark_smallcap | +1,816 | +0.90% |
| oracle | +1,142 | +0.54% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold | -427 | -0.25% |
| nifty_calls | -464 | -0.23% |
| random_hold | -682 | -0.32% |
| intraweek | -864 | -0.42% |

Average per day so far: unified Rs +617, benchmark Rs +588, intramonth Rs +326, oracle Rs +296, random_hold Rs +248, snake_abs_exit_conv Rs +246, snake_abs_exit Rs +222, intraweek Rs +164, benchmark_smallcap Rs +84, snake_abs Rs +76, snake_abs_conv Rs +74, nifty_calls Rs +32, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -74, snake_anaconda Rs -108, snake_viper_tick Rs -227, snake_nonews Rs -270, snake Rs -289, gold Rs -693

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.