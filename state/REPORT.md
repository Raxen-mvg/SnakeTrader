# Paper trading report

Updated 2026-12-07 13:13 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,174 | +14.09% | 0 | - | 236 |
| benchmark | 224,931 | +12.47% | 0 | - | 237 |
| oracle | 217,042 | +8.52% | 0 | - | 233 |
| intramonth | 216,681 | +8.34% | 0 | - | 235 |
| random_hold | 212,307 | +6.15% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,471 | +5.24% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,148 | +4.07% | 3 | 67% | 414 |
| intraweek | 206,854 | +3.43% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,248 | +2.12% | 0 | - | 237 |
| snake_abs | 200,202 | +0.10% | 1 | 100% | 255 |
| snake_abs_conv | 200,014 | +0.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 193,778 | -3.11% | 19 | 42% | 3,269 |
| snake_anaconda | 192,744 | -3.63% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_viper_tick | 189,331 | -5.33% | 18 | 39% | 3,056 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,737 | -13.13% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,924 (-4.54%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,113 | +3.03% |
| oracle | +3,787 | +1.78% |
| random_hold | +1,339 | +0.64% |
| unified | +1,007 | +0.44% |
| intramonth | +594 | +0.28% |
| benchmark_smallcap | +460 | +0.23% |
| benchmark | +8 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -828 | -0.40% |
| snake_anaconda | -892 | -0.46% |
| snake_abs | -1,390 | -0.69% |
| snake_abs_conv | -1,391 | -0.69% |
| snake_abs_exit | -2,342 | -1.10% |
| snake_abs_exit_conv | -2,473 | -1.17% |
| snake_viper_tick | -4,318 | -2.23% |
| snake_viper_wild | -4,460 | -2.25% |

Average per day so far: unified Rs +587, benchmark Rs +519, oracle Rs +355, intramonth Rs +348, random_hold Rs +256, snake_abs_exit Rs +233, snake_abs_exit_conv Rs +181, intraweek Rs +143, benchmark_smallcap Rs +97, snake_abs Rs +4, snake_abs_conv Rs +0, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -156, snake_anaconda Rs -169, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, snake_viper_tick Rs -288, gold Rs -547

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.