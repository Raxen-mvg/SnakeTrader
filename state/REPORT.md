# Paper trading report

Updated 2026-12-08 13:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,803 | +14.40% | 0 | - | 236 |
| benchmark | 227,257 | +13.63% | 0 | - | 237 |
| oracle | 217,732 | +8.87% | 0 | - | 233 |
| intramonth | 217,421 | +8.71% | 0 | - | 235 |
| random_hold | 212,324 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,231 | +5.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,870 | +3.94% | 3 | 67% | 414 |
| intraweek | 206,967 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,788 | -0.61% | 1 | 100% | 255 |
| snake_abs_conv | 198,594 | -0.70% | 1 | 100% | 255 |
| snake_viper_wild | 197,187 | -1.41% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,579 | -3.71% | 18 | 39% | 3,056 |
| snake_anaconda | 192,437 | -3.78% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,770 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,445 (-4.28%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,446 | +0.64% |
| benchmark_smallcap | +751 | +0.37% |
| snake_viper_wild | +581 | +0.29% |
| snake_viper_tick | +517 | +0.27% |
| oracle | +478 | +0.22% |
| snake_abs_exit | +466 | +0.22% |
| intramonth | +291 | +0.13% |
| unified | +196 | +0.09% |
| snake_anaconda | +188 | +0.10% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -216 | -0.11% |
| snake_abs_conv | -219 | -0.11% |
| snake_abs_exit_conv | -526 | -0.25% |
| intraweek | -584 | -0.28% |
| random_hold | -589 | -0.28% |
| gold | -674 | -0.39% |

Average per day so far: unified Rs +588, benchmark Rs +556, oracle Rs +362, intramonth Rs +356, random_hold Rs +252, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +171, intraweek Rs +142, benchmark_smallcap Rs +117, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -69, snake_anaconda Rs -172, snake_viper_tick Rs -195, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.