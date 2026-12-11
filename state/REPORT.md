# Paper trading report

Updated 2026-12-11 15:16 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,385 | +13.19% | 0 | - | 237 |
| unified | 222,780 | +11.39% | 0 | - | 236 |
| oracle | 215,574 | +7.79% | 1 | 0% | 279 |
| random_hold | 212,933 | +6.47% | 16 | 69% | 1,247 |
| intramonth | 212,741 | +6.37% | 0 | - | 235 |
| snake_abs_exit | 210,591 | +5.30% | 2 | 50% | 345 |
| intraweek | 207,831 | +3.92% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,819 | +3.41% | 3 | 67% | 414 |
| benchmark_smallcap | 204,136 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,377 | -0.81% | 1 | 100% | 255 |
| snake_abs_conv | 198,218 | -0.89% | 1 | 100% | 255 |
| snake_anaconda | 192,491 | -3.75% | 3 | 33% | 374 |
| snake_viper_wild | 189,661 | -5.17% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,275 | -7.36% | 18 | 39% | 3,056 |
| gold | 171,518 | -14.24% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,763 (-5.62%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,377 | +0.61% |
| intraweek | +1,098 | +0.53% |
| snake_viper_wild | +619 | +0.33% |
| snake_viper_tick | +577 | +0.31% |
| random_hold | +382 | +0.18% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -493 | -0.24% |
| snake_abs_exit | -726 | -0.34% |
| snake_anaconda | -1,245 | -0.64% |
| snake_abs_exit_conv | -1,305 | -0.63% |
| oracle | -1,424 | -0.66% |
| gold | -1,858 | -1.07% |
| snake_abs | -2,063 | -1.03% |
| snake_abs_conv | -2,064 | -1.03% |
| unified | -3,167 | -1.40% |
| intramonth | -3,773 | -1.74% |

Average per day so far: benchmark Rs +507, unified Rs +438, oracle Rs +299, random_hold Rs +249, intramonth Rs +245, snake_abs_exit Rs +216, intraweek Rs +151, snake_abs_exit_conv Rs +139, benchmark_smallcap Rs +86, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -32, snake_abs_conv Rs -36, snake_anaconda Rs -160, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -235, snake Rs -238, snake_viper_tick Rs -359, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.