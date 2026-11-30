# Paper trading report

Updated 2026-11-30 10:15 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,641 | +13.32% | 0 | - | 236 |
| benchmark | 224,923 | +12.46% | 0 | - | 237 |
| intramonth | 213,823 | +6.91% | 0 | - | 235 |
| oracle | 213,096 | +6.55% | 0 | - | 233 |
| random_hold | 211,561 | +5.78% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,600 | +4.30% | 2 | 50% | 345 |
| intraweek | 208,333 | +4.17% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,361 | +3.68% | 2 | 50% | 345 |
| benchmark_smallcap | 203,138 | +1.57% | 0 | - | 237 |
| snake_abs | 202,125 | +1.06% | 1 | 100% | 255 |
| snake_abs_conv | 201,977 | +0.99% | 1 | 100% | 255 |
| nifty_calls | 200,106 | +0.05% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,861 | -2.07% | 17 | 47% | 2,973 |
| snake_anaconda | 194,679 | -2.66% | 3 | 33% | 374 |
| snake_viper_tick | 191,216 | -4.39% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,268 | -14.87% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,494 (-4.75%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| unified | +3,176 | +1.42% |
| snake_abs_exit | +3,068 | +1.50% |
| snake_viper_wild | +3,006 | +1.56% |
| intramonth | +2,662 | +1.26% |
| snake_abs_conv | +2,463 | +1.24% |
| snake_abs | +2,421 | +1.21% |
| snake_abs_exit_conv | +2,065 | +1.00% |
| benchmark_smallcap | +1,693 | +0.84% |
| snake_anaconda | +1,655 | +0.86% |
| snake_viper_tick | +1,639 | +0.86% |
| oracle | +1,496 | +0.71% |
| benchmark | +1,484 | +0.66% |
| intraweek | +437 | +0.21% |
| random_hold | +195 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -362 | -0.21% |
| nifty_calls | -1,730 | -0.86% |

Average per day so far: unified Rs +620, benchmark Rs +580, intramonth Rs +321, oracle Rs +305, random_hold Rs +269, snake_abs_exit_conv Rs +215, intraweek Rs +194, snake_abs_exit Rs +184, benchmark_smallcap Rs +80, snake_abs Rs +52, snake_abs_conv Rs +49, nifty_calls Rs +2, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -118, snake_anaconda Rs -140, snake_nonews Rs -270, snake_viper_tick Rs -274, snake Rs -289, gold Rs -691

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.