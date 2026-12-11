# Paper trading report

Updated 2026-12-11 13:34 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,209 | +13.10% | 0 | - | 237 |
| unified | 221,888 | +10.94% | 0 | - | 236 |
| oracle | 215,528 | +7.76% | 1 | 0% | 279 |
| intramonth | 212,948 | +6.47% | 0 | - | 235 |
| random_hold | 212,526 | +6.26% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,787 | +5.39% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,786 | +3.89% | 3 | 67% | 414 |
| intraweek | 207,665 | +3.83% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,845 | +1.92% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,290 | -0.35% | 1 | 100% | 255 |
| snake_abs_conv | 199,113 | -0.44% | 1 | 100% | 255 |
| snake_viper_wild | 192,490 | -3.75% | 19 | 42% | 3,269 |
| snake_anaconda | 192,450 | -3.77% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,048 | -5.98% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,761 | -14.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,513 (-5.74%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,448 | +1.82% |
| snake_viper_tick | +3,351 | +1.81% |
| benchmark | +1,201 | +0.53% |
| intraweek | +932 | +0.45% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| random_hold | -25 | -0.01% |
| snake_abs_exit_conv | -338 | -0.16% |
| snake_abs_exit | -530 | -0.25% |
| benchmark_smallcap | -785 | -0.38% |
| snake_abs | -1,150 | -0.57% |
| snake_abs_conv | -1,168 | -0.58% |
| snake_anaconda | -1,286 | -0.66% |
| oracle | -1,469 | -0.68% |
| gold | -2,614 | -1.51% |
| intramonth | -3,566 | -1.65% |
| unified | -4,060 | -1.80% |

Average per day so far: benchmark Rs +504, unified Rs +421, oracle Rs +299, intramonth Rs +249, random_hold Rs +241, snake_abs_exit Rs +220, snake_abs_exit_conv Rs +159, intraweek Rs +147, benchmark_smallcap Rs +80, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -14, snake_abs_conv Rs -18, snake_anaconda Rs -161, snake_viper_wild Rs -171, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -292, gold Rs -562

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.