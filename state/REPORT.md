# Paper trading report

Updated 2026-12-07 12:10 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,100 | +14.05% | 0 | - | 236 |
| benchmark | 224,939 | +12.47% | 0 | - | 237 |
| intramonth | 216,583 | +8.29% | 0 | - | 235 |
| oracle | 216,396 | +8.20% | 0 | - | 233 |
| random_hold | 212,357 | +6.18% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,665 | +5.33% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,086 | +4.04% | 3 | 67% | 414 |
| intraweek | 207,205 | +3.60% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,580 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,400 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 194,953 | -2.52% | 19 | 42% | 3,269 |
| snake_anaconda | 192,553 | -3.72% | 3 | 33% | 374 |
| snake_viper_tick | 190,456 | -4.77% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,326 | -13.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,753 (-4.62%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,702 | +2.79% |
| oracle | +3,142 | +1.47% |
| random_hold | +1,389 | +0.66% |
| unified | +933 | +0.41% |
| intramonth | +495 | +0.23% |
| benchmark_smallcap | +359 | +0.18% |
| benchmark | +15 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -477 | -0.23% |
| snake_anaconda | -1,083 | -0.56% |
| snake_abs_conv | -2,004 | -0.99% |
| snake_abs | -2,012 | -1.00% |
| snake_abs_exit | -2,148 | -1.01% |
| snake_abs_exit_conv | -2,535 | -1.20% |
| snake_viper_tick | -3,193 | -1.65% |
| snake_viper_wild | -3,284 | -1.66% |

Average per day so far: unified Rs +585, benchmark Rs +520, intramonth Rs +345, oracle Rs +342, random_hold Rs +257, snake_abs_exit Rs +237, snake_abs_exit_conv Rs +180, intraweek Rs +150, benchmark_smallcap Rs +94, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_viper_wild Rs -126, snake_anaconda Rs -173, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -258, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.