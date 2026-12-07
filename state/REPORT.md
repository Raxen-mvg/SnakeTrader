# Paper trading report

Updated 2026-12-07 13:10 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,164 | +14.08% | 0 | - | 236 |
| benchmark | 224,931 | +12.47% | 0 | - | 237 |
| oracle | 216,955 | +8.48% | 0 | - | 233 |
| intramonth | 216,643 | +8.32% | 0 | - | 235 |
| random_hold | 212,311 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,363 | +5.18% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,045 | +4.02% | 3 | 67% | 414 |
| intraweek | 206,886 | +3.44% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,282 | +2.14% | 0 | - | 237 |
| snake_abs | 200,105 | +0.05% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,915 | -0.04% | 1 | 100% | 255 |
| snake_viper_wild | 193,811 | -3.09% | 19 | 42% | 3,269 |
| snake_anaconda | 192,647 | -3.68% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_viper_tick | 189,364 | -5.32% | 18 | 39% | 3,056 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,754 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,902 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,129 | +3.04% |
| oracle | +3,700 | +1.74% |
| random_hold | +1,343 | +0.64% |
| unified | +996 | +0.44% |
| intramonth | +555 | +0.26% |
| benchmark_smallcap | +493 | +0.24% |
| benchmark | +8 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -796 | -0.38% |
| snake_anaconda | -989 | -0.51% |
| snake_abs | -1,487 | -0.74% |
| snake_abs_conv | -1,489 | -0.74% |
| snake_abs_exit | -2,450 | -1.15% |
| snake_abs_exit_conv | -2,576 | -1.22% |
| snake_viper_tick | -4,285 | -2.21% |
| snake_viper_wild | -4,426 | -2.23% |

Average per day so far: unified Rs +587, benchmark Rs +519, oracle Rs +353, intramonth Rs +347, random_hold Rs +256, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +179, intraweek Rs +143, benchmark_smallcap Rs +97, snake_abs Rs +2, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs_conv Rs -2, snake_viper_wild Rs -155, snake_anaconda Rs -171, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, snake_viper_tick Rs -287, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.