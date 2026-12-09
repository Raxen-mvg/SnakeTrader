# Paper trading report

Updated 2026-12-09 15:30 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,380 | +14.19% | 0 | - | 236 |
| benchmark | 226,522 | +13.26% | 0 | - | 237 |
| oracle | 217,531 | +8.77% | 1 | 0% | 279 |
| intramonth | 217,284 | +8.64% | 0 | - | 235 |
| random_hold | 212,948 | +6.47% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,365 | +5.68% | 2 | 50% | 345 |
| intraweek | 208,626 | +4.31% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,792 | +3.90% | 3 | 67% | 414 |
| benchmark_smallcap | 205,930 | +2.96% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,436 | -0.28% | 1 | 100% | 255 |
| snake_abs_conv | 199,261 | -0.37% | 1 | 100% | 255 |
| snake_viper_wild | 194,619 | -2.69% | 19 | 42% | 3,269 |
| snake_anaconda | 192,807 | -3.60% | 3 | 33% | 374 |
| snake_viper_tick | 190,087 | -4.96% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,573 | -13.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,464 (-4.27%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,490 | +0.72% |
| benchmark_smallcap | +1,043 | +0.51% |
| snake_abs_conv | +893 | +0.45% |
| snake_abs | +876 | +0.44% |
| snake_anaconda | +524 | +0.27% |
| random_hold | +386 | +0.18% |
| snake_abs_exit | +335 | +0.16% |
| snake_abs_exit_conv | +140 | +0.07% |
| oracle | +38 | +0.02% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold | -115 | -0.07% |
| benchmark | -199 | -0.09% |
| intramonth | -253 | -0.12% |
| unified | -420 | -0.18% |
| snake_viper_tick | -1,591 | -0.83% |
| snake_viper_wild | -1,640 | -0.84% |

Average per day so far: unified Rs +568, benchmark Rs +530, oracle Rs +351, intramonth Rs +346, random_hold Rs +259, snake_abs_exit Rs +242, intraweek Rs +173, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +129, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_viper_wild Rs -128, snake_anaconda Rs -160, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -254, gold Rs -529

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.