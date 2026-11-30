# Paper trading report

Updated 2026-11-30 10:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,321 | +13.16% | 0 | - | 236 |
| benchmark | 225,183 | +12.59% | 0 | - | 237 |
| intramonth | 213,862 | +6.93% | 0 | - | 235 |
| oracle | 212,711 | +6.36% | 0 | - | 233 |
| random_hold | 210,839 | +5.42% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,126 | +4.56% | 2 | 50% | 345 |
| snake_abs_exit | 207,948 | +3.97% | 2 | 50% | 345 |
| intraweek | 207,086 | +3.54% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| snake_abs | 202,383 | +1.19% | 1 | 100% | 255 |
| snake_abs_conv | 202,234 | +1.12% | 1 | 100% | 255 |
| nifty_calls | 201,257 | +0.63% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,792 | -1.60% | 17 | 47% | 2,973 |
| snake_anaconda | 195,227 | -2.39% | 3 | 33% | 374 |
| snake_viper_tick | 192,139 | -3.93% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,824 | -15.09% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,253 (-4.87%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,937 | +2.04% |
| snake_abs_exit | +3,654 | +1.79% |
| unified | +2,855 | +1.28% |
| snake_abs_conv | +2,720 | +1.36% |
| intramonth | +2,700 | +1.28% |
| snake_abs | +2,680 | +1.34% |
| snake_abs_exit_conv | +2,591 | +1.25% |
| snake_viper_tick | +2,561 | +1.35% |
| snake_anaconda | +2,203 | +1.14% |
| benchmark_smallcap | +1,782 | +0.89% |
| benchmark | +1,744 | +0.78% |
| oracle | +1,111 | +0.53% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| random_hold | -527 | -0.25% |
| nifty_calls | -578 | -0.29% |
| gold | -806 | -0.47% |
| intraweek | -809 | -0.39% |

Average per day so far: unified Rs +612, benchmark Rs +586, intramonth Rs +322, oracle Rs +296, random_hold Rs +252, snake_abs_exit_conv Rs +228, snake_abs_exit Rs +199, intraweek Rs +165, benchmark_smallcap Rs +83, snake_abs Rs +58, snake_abs_conv Rs +56, nifty_calls Rs +29, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -92, snake_anaconda Rs -126, snake_viper_tick Rs -246, snake_nonews Rs -270, snake Rs -289, gold Rs -702

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.