# Paper trading report

Updated 2026-12-08 13:31 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,906 | +14.45% | 0 | - | 236 |
| benchmark | 227,272 | +13.64% | 0 | - | 237 |
| oracle | 217,863 | +8.93% | 0 | - | 233 |
| intramonth | 217,506 | +8.75% | 0 | - | 235 |
| random_hold | 212,360 | +6.18% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,616 | +5.31% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,265 | +3.63% | 3 | 67% | 414 |
| intraweek | 207,017 | +3.51% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,481 | +2.74% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,065 | -0.97% | 1 | 100% | 255 |
| snake_viper_wild | 198,048 | -0.98% | 19 | 42% | 3,269 |
| snake_abs_conv | 197,863 | -1.07% | 1 | 100% | 255 |
| snake_viper_tick | 193,414 | -3.29% | 18 | 39% | 3,056 |
| snake_anaconda | 191,630 | -4.18% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,836 | -13.08% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,540 (-4.23%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,461 | +0.65% |
| snake_viper_wild | +1,442 | +0.73% |
| snake_viper_tick | +1,352 | +0.70% |
| benchmark_smallcap | +964 | +0.47% |
| oracle | +609 | +0.28% |
| intramonth | +377 | +0.17% |
| unified | +299 | +0.13% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -150 | -0.07% |
| intraweek | -534 | -0.26% |
| random_hold | -553 | -0.26% |
| gold | -608 | -0.35% |
| snake_anaconda | -619 | -0.32% |
| snake_abs | -940 | -0.47% |
| snake_abs_conv | -950 | -0.48% |
| snake_abs_exit_conv | -1,130 | -0.54% |

Average per day so far: unified Rs +590, benchmark Rs +557, oracle Rs +365, intramonth Rs +357, random_hold Rs +252, snake_abs_exit Rs +231, snake_abs_exit_conv Rs +158, intraweek Rs +143, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -41, snake_abs_conv Rs -46, snake_viper_wild Rs -48, snake_viper_tick Rs -173, snake_anaconda Rs -190, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.