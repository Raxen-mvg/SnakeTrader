# Paper trading report

Updated 2026-12-07 13:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,609 | +14.30% | 0 | - | 236 |
| benchmark | 224,992 | +12.50% | 0 | - | 237 |
| oracle | 217,236 | +8.62% | 0 | - | 233 |
| intramonth | 217,040 | +8.52% | 0 | - | 235 |
| random_hold | 212,565 | +6.28% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,666 | +5.33% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,820 | +4.41% | 3 | 67% | 414 |
| intraweek | 207,168 | +3.58% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,304 | +2.15% | 0 | - | 237 |
| snake_abs | 200,095 | +0.05% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,910 | -0.04% | 1 | 100% | 255 |
| snake_viper_wild | 195,768 | -2.12% | 19 | 42% | 3,269 |
| snake_anaconda | 192,848 | -3.58% | 3 | 33% | 374 |
| snake_viper_tick | 191,281 | -4.36% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,169 (-4.42%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,064 | +3.00% |
| oracle | +3,981 | +1.87% |
| random_hold | +1,598 | +0.76% |
| unified | +1,442 | +0.64% |
| intramonth | +952 | +0.44% |
| benchmark_smallcap | +516 | +0.25% |
| benchmark | +69 | +0.03% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -514 | -0.25% |
| snake_anaconda | -788 | -0.41% |
| snake_abs_conv | -1,494 | -0.74% |
| snake_abs | -1,497 | -0.74% |
| snake_abs_exit_conv | -1,801 | -0.85% |
| snake_abs_exit | -2,147 | -1.01% |
| snake_viper_tick | -2,368 | -1.22% |
| snake_viper_wild | -2,470 | -1.25% |

Average per day so far: unified Rs +596, benchmark Rs +521, oracle Rs +359, intramonth Rs +355, random_hold Rs +262, snake_abs_exit Rs +237, snake_abs_exit_conv Rs +196, intraweek Rs +149, benchmark_smallcap Rs +98, snake_abs Rs +2, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs_conv Rs -2, snake_viper_wild Rs -106, snake_anaconda Rs -166, nifty_calls Rs -220, snake_viper_tick Rs -236, snake_nonews Rs -241, snake Rs -258, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.