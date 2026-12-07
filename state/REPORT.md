# Paper trading report

Updated 2026-12-07 13:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,588 | +14.29% | 0 | - | 236 |
| benchmark | 224,939 | +12.47% | 0 | - | 237 |
| oracle | 217,166 | +8.58% | 0 | - | 233 |
| intramonth | 217,068 | +8.53% | 0 | - | 235 |
| random_hold | 212,552 | +6.28% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,552 | +5.28% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,722 | +4.36% | 3 | 67% | 414 |
| intraweek | 207,255 | +3.63% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,214 | +2.11% | 0 | - | 237 |
| snake_abs | 200,220 | +0.11% | 1 | 100% | 255 |
| snake_abs_conv | 200,031 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,598 | -2.20% | 19 | 42% | 3,269 |
| snake_anaconda | 192,760 | -3.62% | 3 | 33% | 374 |
| snake_viper_tick | 191,116 | -4.44% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,671 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,142 (-4.43%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,047 | +2.99% |
| oracle | +3,911 | +1.83% |
| random_hold | +1,585 | +0.75% |
| unified | +1,421 | +0.62% |
| intramonth | +981 | +0.45% |
| benchmark_smallcap | +426 | +0.21% |
| benchmark | +15 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -427 | -0.21% |
| snake_anaconda | -876 | -0.45% |
| snake_abs | -1,372 | -0.68% |
| snake_abs_conv | -1,373 | -0.68% |
| snake_abs_exit_conv | -1,899 | -0.90% |
| snake_abs_exit | -2,261 | -1.06% |
| snake_viper_tick | -2,533 | -1.31% |
| snake_viper_wild | -2,640 | -1.33% |

Average per day so far: unified Rs +596, benchmark Rs +520, oracle Rs +358, intramonth Rs +356, random_hold Rs +262, snake_abs_exit Rs +234, snake_abs_exit_conv Rs +194, intraweek Rs +151, benchmark_smallcap Rs +96, snake_abs Rs +5, snake_abs_conv Rs +1, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -110, snake_anaconda Rs -168, nifty_calls Rs -220, snake_viper_tick Rs -240, snake_nonews Rs -241, snake Rs -258, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.