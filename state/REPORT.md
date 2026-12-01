# Paper trading report

Updated 2026-12-01 10:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,616 | +13.31% | 0 | - | 236 |
| benchmark | 226,270 | +13.13% | 0 | - | 237 |
| intramonth | 213,710 | +6.86% | 0 | - | 235 |
| oracle | 212,845 | +6.42% | 0 | - | 233 |
| random_hold | 211,073 | +5.54% | 15 | 73% | 1,219 |
| intraweek | 208,252 | +4.13% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,334 | +3.17% | 3 | 67% | 385 |
| snake_abs_exit | 206,267 | +3.13% | 2 | 50% | 345 |
| benchmark_smallcap | 204,865 | +2.43% | 0 | - | 237 |
| nifty_calls | 203,517 | +1.76% | 3 | 33% | 231 |
| snake_abs | 200,064 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,876 | -0.06% | 1 | 100% | 255 |
| snake_viper_wild | 198,792 | -0.60% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,116 | -2.94% | 16 | 44% | 2,768 |
| snake_anaconda | 192,023 | -3.99% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,342 | -16.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,766 (-5.12%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,162 | +1.62% |
| snake_viper_tick | +3,124 | +1.64% |
| snake_abs_exit | +2,269 | +1.11% |
| benchmark_smallcap | +1,726 | +0.85% |
| snake_abs | +1,217 | +0.61% |
| snake_abs_conv | +1,213 | +0.61% |
| snake_abs_exit_conv | +1,151 | +0.56% |
| snake_anaconda | +613 | +0.32% |
| random_hold | +534 | +0.25% |
| intraweek | +509 | +0.24% |
| unified | +450 | +0.20% |
| intramonth | +310 | +0.14% |
| oracle | +248 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -260 | -0.12% |
| gold | -1,052 | -0.62% |
| nifty_calls | -3,999 | -1.93% |

Average per day so far: unified Rs +605, benchmark Rs +597, intramonth Rs +312, oracle Rs +292, random_hold Rs +252, intraweek Rs +188, snake_abs_exit_conv Rs +154, snake_abs_exit Rs +153, benchmark_smallcap Rs +122, nifty_calls Rs +80, snake_abs Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -3, snake_viper_wild Rs -34, snake_viper_tick Rs -178, snake_anaconda Rs -205, snake_nonews Rs -264, snake Rs -282, gold Rs -742

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.