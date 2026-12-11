# Paper trading report

Updated 2026-12-11 13:46 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 222,598 | +11.30% | 0 | - | 236 |
| oracle | 216,285 | +8.14% | 1 | 0% | 279 |
| intramonth | 213,151 | +6.58% | 0 | - | 235 |
| random_hold | 212,703 | +6.35% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,805 | +5.40% | 2 | 50% | 345 |
| intraweek | 207,820 | +3.91% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,141 | +3.57% | 3 | 67% | 414 |
| benchmark_smallcap | 203,889 | +1.95% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,275 | -0.36% | 1 | 100% | 255 |
| snake_abs_conv | 199,095 | -0.45% | 1 | 100% | 255 |
| snake_anaconda | 192,663 | -3.67% | 3 | 33% | 374 |
| snake_viper_wild | 190,640 | -4.68% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,226 | -6.89% | 18 | 39% | 3,056 |
| gold | 170,531 | -14.73% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,854 (-5.57%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,599 | +0.85% |
| snake_viper_tick | +1,529 | +0.83% |
| benchmark | +1,186 | +0.53% |
| intraweek | +1,086 | +0.53% |
| random_hold | +151 | +0.07% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -512 | -0.24% |
| oracle | -713 | -0.33% |
| benchmark_smallcap | -740 | -0.36% |
| snake_abs_exit_conv | -983 | -0.47% |
| snake_anaconda | -1,073 | -0.55% |
| snake_abs | -1,165 | -0.58% |
| snake_abs_conv | -1,186 | -0.59% |
| gold | -2,844 | -1.64% |
| unified | -3,349 | -1.48% |
| intramonth | -3,363 | -1.55% |

Average per day so far: benchmark Rs +504, unified Rs +435, oracle Rs +313, intramonth Rs +253, random_hold Rs +244, snake_abs_exit Rs +221, intraweek Rs +150, snake_abs_exit_conv Rs +146, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -14, snake_abs_conv Rs -18, snake_anaconda Rs -156, nifty_calls Rs -203, snake_viper_wild Rs -213, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -336, gold Rs -567

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.