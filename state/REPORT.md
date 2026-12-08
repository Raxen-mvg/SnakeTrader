# Paper trading report

Updated 2026-12-08 14:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,917 | +14.46% | 0 | - | 236 |
| benchmark | 227,065 | +13.53% | 0 | - | 237 |
| oracle | 217,647 | +8.82% | 0 | - | 233 |
| intramonth | 217,637 | +8.82% | 0 | - | 235 |
| random_hold | 212,496 | +6.25% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,152 | +5.58% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,690 | +3.85% | 3 | 67% | 414 |
| intraweek | 207,140 | +3.57% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,145 | +2.57% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,464 | -0.77% | 1 | 100% | 255 |
| snake_abs_conv | 198,274 | -0.86% | 1 | 100% | 255 |
| snake_viper_wild | 197,096 | -1.45% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,487 | -3.76% | 18 | 39% | 3,056 |
| snake_anaconda | 192,306 | -3.85% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,556 | -13.22% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,505 (-4.25%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,255 | +0.56% |
| benchmark_smallcap | +628 | +0.31% |
| intramonth | +507 | +0.23% |
| snake_viper_wild | +490 | +0.25% |
| snake_viper_tick | +424 | +0.22% |
| oracle | +393 | +0.18% |
| snake_abs_exit | +386 | +0.18% |
| unified | +310 | +0.14% |
| snake_anaconda | +58 | +0.03% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intraweek | -411 | -0.20% |
| random_hold | -418 | -0.20% |
| snake_abs_conv | -539 | -0.27% |
| snake_abs | -540 | -0.27% |
| snake_abs_exit_conv | -705 | -0.34% |
| gold | -888 | -0.51% |

Average per day so far: unified Rs +590, benchmark Rs +552, oracle Rs +360, intramonth Rs +360, random_hold Rs +255, snake_abs_exit Rs +242, snake_abs_exit_conv Rs +167, intraweek Rs +146, benchmark_smallcap Rs +114, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -33, snake_abs_conv Rs -38, snake_viper_wild Rs -71, snake_anaconda Rs -175, snake_viper_tick Rs -198, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -540

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.