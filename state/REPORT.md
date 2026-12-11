# Paper trading report

Updated 2026-12-11 13:37 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 221,827 | +10.91% | 0 | - | 236 |
| oracle | 215,551 | +7.78% | 1 | 0% | 279 |
| intramonth | 212,871 | +6.44% | 0 | - | 235 |
| random_hold | 212,699 | +6.35% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,863 | +5.43% | 2 | 50% | 345 |
| intraweek | 207,862 | +3.93% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,819 | +3.91% | 3 | 67% | 414 |
| benchmark_smallcap | 203,889 | +1.95% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,293 | -0.35% | 1 | 100% | 255 |
| snake_abs_conv | 199,115 | -0.44% | 1 | 100% | 255 |
| snake_viper_wild | 192,569 | -3.71% | 19 | 42% | 3,269 |
| snake_anaconda | 192,452 | -3.77% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,123 | -5.94% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,975 | -14.51% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,525 (-5.74%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,527 | +1.87% |
| snake_viper_tick | +3,425 | +1.85% |
| benchmark | +1,186 | +0.53% |
| intraweek | +1,129 | +0.55% |
| random_hold | +147 | +0.07% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -305 | -0.15% |
| snake_abs_exit | -453 | -0.21% |
| benchmark_smallcap | -740 | -0.36% |
| snake_abs | -1,148 | -0.57% |
| snake_abs_conv | -1,166 | -0.58% |
| snake_anaconda | -1,284 | -0.66% |
| oracle | -1,446 | -0.67% |
| gold | -2,400 | -1.38% |
| intramonth | -3,642 | -1.68% |
| unified | -4,121 | -1.82% |

Average per day so far: benchmark Rs +504, unified Rs +420, oracle Rs +299, intramonth Rs +248, random_hold Rs +244, snake_abs_exit Rs +222, snake_abs_exit_conv Rs +160, intraweek Rs +151, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -14, snake_abs_conv Rs -18, snake_anaconda Rs -161, snake_viper_wild Rs -169, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -290, gold Rs -558

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.