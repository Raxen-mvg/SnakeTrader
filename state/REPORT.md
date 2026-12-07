# Paper trading report

Updated 2026-12-07 12:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,168 | +14.08% | 0 | - | 236 |
| benchmark | 224,801 | +12.40% | 0 | - | 237 |
| intramonth | 216,631 | +8.32% | 0 | - | 235 |
| oracle | 216,309 | +8.15% | 0 | - | 233 |
| random_hold | 212,320 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,264 | +5.13% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,934 | +3.97% | 3 | 67% | 414 |
| intraweek | 207,007 | +3.50% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,251 | -0.38% | 1 | 100% | 255 |
| snake_abs_conv | 199,071 | -0.46% | 1 | 100% | 255 |
| snake_viper_wild | 195,364 | -2.32% | 19 | 42% | 3,269 |
| snake_anaconda | 192,279 | -3.86% | 3 | 33% | 374 |
| snake_viper_tick | 190,866 | -4.57% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,293 | -13.35% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,754 (-4.62%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,669 | +2.77% |
| oracle | +3,054 | +1.43% |
| random_hold | +1,353 | +0.64% |
| unified | +1,001 | +0.44% |
| intramonth | +544 | +0.25% |
| benchmark_smallcap | +359 | +0.18% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -122 | -0.05% |
| intraweek | -675 | -0.33% |
| snake_anaconda | -1,357 | -0.70% |
| snake_abs_conv | -2,333 | -1.16% |
| snake_abs | -2,342 | -1.16% |
| snake_abs_exit | -2,550 | -1.20% |
| snake_abs_exit_conv | -2,687 | -1.28% |
| snake_viper_tick | -2,783 | -1.44% |
| snake_viper_wild | -2,874 | -1.45% |

Average per day so far: unified Rs +587, benchmark Rs +517, intramonth Rs +346, oracle Rs +340, random_hold Rs +257, snake_abs_exit Rs +228, snake_abs_exit_conv Rs +176, intraweek Rs +146, benchmark_smallcap Rs +94, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -16, snake_abs_conv Rs -21, snake_viper_wild Rs -116, snake_anaconda Rs -180, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -247, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.