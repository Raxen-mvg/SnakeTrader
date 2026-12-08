# Paper trading report

Updated 2026-12-08 13:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,853 | +14.43% | 0 | - | 236 |
| benchmark | 227,226 | +13.61% | 0 | - | 237 |
| oracle | 217,831 | +8.92% | 0 | - | 233 |
| intramonth | 217,559 | +8.78% | 0 | - | 235 |
| random_hold | 212,236 | +6.12% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,662 | +5.33% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,298 | +3.65% | 3 | 67% | 414 |
| intraweek | 206,916 | +3.46% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,324 | +2.66% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,028 | -0.99% | 1 | 100% | 255 |
| snake_viper_wild | 197,894 | -1.05% | 19 | 42% | 3,269 |
| snake_abs_conv | 197,826 | -1.09% | 1 | 100% | 255 |
| snake_viper_tick | 193,262 | -3.37% | 18 | 39% | 3,056 |
| snake_anaconda | 191,633 | -4.18% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,803 | -13.10% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,495 (-4.25%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,415 | +0.63% |
| snake_viper_wild | +1,287 | +0.66% |
| snake_viper_tick | +1,200 | +0.62% |
| benchmark_smallcap | +807 | +0.40% |
| oracle | +577 | +0.27% |
| intramonth | +430 | +0.20% |
| unified | +246 | +0.11% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -104 | -0.05% |
| snake_anaconda | -615 | -0.32% |
| intraweek | -635 | -0.31% |
| gold | -641 | -0.37% |
| random_hold | -677 | -0.32% |
| snake_abs | -976 | -0.49% |
| snake_abs_conv | -987 | -0.50% |
| snake_abs_exit_conv | -1,097 | -0.53% |

Average per day so far: unified Rs +589, benchmark Rs +556, oracle Rs +364, intramonth Rs +358, random_hold Rs +250, snake_abs_exit Rs +232, snake_abs_exit_conv Rs +159, intraweek Rs +141, benchmark_smallcap Rs +118, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -42, snake_abs_conv Rs -47, snake_viper_wild Rs -51, snake_viper_tick Rs -177, snake_anaconda Rs -190, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.