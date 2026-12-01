# Paper trading report

Updated 2026-12-01 10:14 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,979 | +13.49% | 0 | - | 236 |
| benchmark | 226,652 | +13.33% | 0 | - | 237 |
| intramonth | 214,053 | +7.03% | 0 | - | 235 |
| oracle | 213,007 | +6.50% | 0 | - | 233 |
| random_hold | 211,217 | +5.61% | 15 | 73% | 1,219 |
| intraweek | 208,419 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,435 | +3.22% | 3 | 67% | 385 |
| snake_abs_exit | 206,305 | +3.15% | 2 | 50% | 345 |
| nifty_calls | 205,647 | +2.82% | 3 | 33% | 231 |
| benchmark_smallcap | 204,831 | +2.42% | 0 | - | 237 |
| snake_abs | 200,143 | +0.07% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,955 | -0.02% | 1 | 100% | 255 |
| snake_viper_wild | 199,441 | -0.28% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,744 | -2.63% | 16 | 44% | 2,768 |
| snake_anaconda | 192,288 | -3.86% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,358 | -16.32% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,114 (-4.94%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,811 | +1.95% |
| snake_viper_tick | +3,751 | +1.96% |
| snake_abs_exit | +2,306 | +1.13% |
| benchmark_smallcap | +1,693 | +0.83% |
| snake_abs | +1,295 | +0.65% |
| snake_abs_conv | +1,293 | +0.65% |
| snake_abs_exit_conv | +1,252 | +0.61% |
| snake_anaconda | +878 | +0.46% |
| unified | +813 | +0.36% |
| random_hold | +678 | +0.32% |
| intraweek | +675 | +0.33% |
| intramonth | +653 | +0.31% |
| oracle | +410 | +0.19% |
| benchmark | +122 | +0.05% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,036 | -0.61% |
| nifty_calls | -1,869 | -0.90% |

Average per day so far: unified Rs +613, benchmark Rs +606, intramonth Rs +319, oracle Rs +296, random_hold Rs +255, intraweek Rs +191, snake_abs_exit_conv Rs +157, snake_abs_exit Rs +154, nifty_calls Rs +128, benchmark_smallcap Rs +121, snake_abs Rs +3, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -1, snake_viper_wild Rs -16, snake_viper_tick Rs -159, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -742

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.