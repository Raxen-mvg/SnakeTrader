# Paper trading report

Updated 2026-12-07 12:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,231 | +14.12% | 0 | - | 236 |
| benchmark | 225,008 | +12.50% | 0 | - | 237 |
| intramonth | 216,763 | +8.38% | 0 | - | 235 |
| oracle | 216,660 | +8.33% | 0 | - | 233 |
| random_hold | 212,431 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,294 | +5.15% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,465 | +4.23% | 3 | 67% | 414 |
| intraweek | 207,246 | +3.62% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,360 | +2.18% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,631 | -0.18% | 1 | 100% | 255 |
| snake_abs_conv | 199,447 | -0.28% | 1 | 100% | 255 |
| snake_viper_wild | 196,527 | -1.74% | 19 | 42% | 3,269 |
| snake_anaconda | 192,393 | -3.80% | 3 | 33% | 374 |
| snake_viper_tick | 192,017 | -3.99% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,671 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,907 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,047 | +2.99% |
| oracle | +3,405 | +1.60% |
| random_hold | +1,463 | +0.69% |
| unified | +1,064 | +0.47% |
| intramonth | +676 | +0.31% |
| benchmark_smallcap | +572 | +0.28% |
| benchmark | +84 | +0.04% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -436 | -0.21% |
| snake_anaconda | -1,243 | -0.64% |
| snake_viper_tick | -1,633 | -0.84% |
| snake_viper_wild | -1,710 | -0.86% |
| snake_abs_conv | -1,958 | -0.97% |
| snake_abs | -1,961 | -0.97% |
| snake_abs_exit_conv | -2,156 | -1.02% |
| snake_abs_exit | -2,519 | -1.18% |

Average per day so far: unified Rs +588, benchmark Rs +521, intramonth Rs +349, oracle Rs +347, random_hold Rs +259, snake_abs_exit Rs +229, snake_abs_exit_conv Rs +188, intraweek Rs +151, benchmark_smallcap Rs +99, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -8, snake_abs_conv Rs -12, snake_viper_wild Rs -87, snake_anaconda Rs -177, snake_viper_tick Rs -216, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.