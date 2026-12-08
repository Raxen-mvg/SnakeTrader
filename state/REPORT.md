# Paper trading report

Updated 2026-12-08 15:30 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,800 | +14.40% | 0 | - | 236 |
| benchmark | 226,721 | +13.36% | 0 | - | 237 |
| intramonth | 217,536 | +8.77% | 0 | - | 235 |
| oracle | 217,494 | +8.75% | 1 | 0% | 279 |
| random_hold | 212,562 | +6.28% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,030 | +5.51% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,652 | +3.83% | 3 | 67% | 414 |
| intraweek | 207,137 | +3.57% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,887 | +2.44% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,560 | -0.72% | 1 | 100% | 255 |
| snake_abs_conv | 198,369 | -0.82% | 1 | 100% | 255 |
| snake_viper_wild | 196,260 | -1.87% | 19 | 42% | 3,269 |
| snake_anaconda | 192,283 | -3.86% | 3 | 33% | 374 |
| snake_viper_tick | 191,678 | -4.16% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,411 (-4.29%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +910 | +0.40% |
| intramonth | +407 | +0.19% |
| benchmark_smallcap | +370 | +0.18% |
| snake_abs_exit | +264 | +0.12% |
| oracle | +240 | +0.11% |
| unified | +193 | +0.08% |
| snake_anaconda | +34 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_viper_wild | -347 | -0.18% |
| random_hold | -351 | -0.17% |
| snake_viper_tick | -385 | -0.20% |
| intraweek | -414 | -0.20% |
| snake_abs_conv | -444 | -0.22% |
| snake_abs | -445 | -0.22% |
| snake_abs_exit_conv | -743 | -0.36% |
| gold | -756 | -0.43% |

Average per day so far: unified Rs +588, benchmark Rs +545, intramonth Rs +358, oracle Rs +357, random_hold Rs +256, snake_abs_exit Rs +240, snake_abs_exit_conv Rs +166, intraweek Rs +146, benchmark_smallcap Rs +109, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -31, snake_abs_conv Rs -35, snake_viper_wild Rs -91, snake_anaconda Rs -175, nifty_calls Rs -215, snake_viper_tick Rs -219, snake_nonews Rs -236, snake Rs -253, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.