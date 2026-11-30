# Paper trading report

Updated 2026-11-30 11:06 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,384 | +13.19% | 0 | - | 236 |
| benchmark | 225,398 | +12.70% | 0 | - | 237 |
| intramonth | 213,713 | +6.86% | 0 | - | 235 |
| oracle | 213,142 | +6.57% | 0 | - | 233 |
| random_hold | 210,846 | +5.42% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,202 | +4.10% | 2 | 50% | 345 |
| intraweek | 207,409 | +3.70% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,290 | +3.65% | 2 | 50% | 345 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| nifty_calls | 202,440 | +1.22% | 3 | 33% | 231 |
| snake_abs | 201,651 | +0.83% | 1 | 100% | 255 |
| snake_abs_conv | 201,494 | +0.75% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,956 | -1.02% | 17 | 47% | 2,973 |
| snake_anaconda | 194,760 | -2.62% | 3 | 33% | 374 |
| snake_viper_tick | 193,252 | -3.37% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,348 | -15.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,251 (-4.87%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +5,100 | +2.65% |
| snake_viper_tick | +3,674 | +1.94% |
| snake_abs_exit | +2,996 | +1.47% |
| unified | +2,919 | +1.31% |
| intramonth | +2,552 | +1.21% |
| snake_abs_conv | +1,981 | +0.99% |
| benchmark | +1,958 | +0.88% |
| snake_abs | +1,947 | +0.97% |
| benchmark_smallcap | +1,782 | +0.89% |
| snake_anaconda | +1,735 | +0.90% |
| snake_abs_exit_conv | +1,667 | +0.81% |
| oracle | +1,542 | +0.73% |
| nifty_calls | +604 | +0.30% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -487 | -0.23% |
| random_hold | -519 | -0.25% |
| gold | -1,282 | -0.75% |

Average per day so far: unified Rs +614, benchmark Rs +591, intramonth Rs +319, oracle Rs +306, random_hold Rs +252, snake_abs_exit_conv Rs +205, snake_abs_exit Rs +182, intraweek Rs +172, benchmark_smallcap Rs +83, nifty_calls Rs +57, snake_abs Rs +40, snake_abs_conv Rs +37, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -58, snake_anaconda Rs -138, snake_viper_tick Rs -211, snake_nonews Rs -270, snake Rs -289, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.