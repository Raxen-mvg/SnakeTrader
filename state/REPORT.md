# Paper trading report

Updated 2026-12-09 12:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,454 | +14.23% | 0 | - | 236 |
| benchmark | 226,614 | +13.31% | 0 | - | 237 |
| intramonth | 217,320 | +8.66% | 0 | - | 235 |
| oracle | 216,174 | +8.09% | 1 | 0% | 279 |
| random_hold | 212,565 | +6.28% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,283 | +5.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,632 | +3.82% | 3 | 67% | 414 |
| intraweek | 207,489 | +3.75% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,806 | +2.90% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,732 | -0.63% | 1 | 100% | 255 |
| snake_abs_conv | 198,541 | -0.73% | 1 | 100% | 255 |
| snake_viper_wild | 194,648 | -2.68% | 19 | 42% | 3,269 |
| snake_anaconda | 191,751 | -4.12% | 3 | 33% | 374 |
| snake_viper_tick | 190,104 | -4.95% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,586 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,181 (-4.41%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark_smallcap | +919 | +0.45% |
| intraweek | +353 | +0.17% |
| snake_abs_exit | +253 | +0.12% |
| snake_abs_conv | +172 | +0.09% |
| snake_abs | +172 | +0.09% |
| random_hold | +3 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit_conv | -20 | -0.01% |
| benchmark | -107 | -0.05% |
| intramonth | -216 | -0.10% |
| unified | -346 | -0.15% |
| snake_anaconda | -532 | -0.28% |
| gold | -1,101 | -0.63% |
| oracle | -1,320 | -0.61% |
| snake_viper_tick | -1,574 | -0.82% |
| snake_viper_wild | -1,611 | -0.82% |

Average per day so far: unified Rs +569, benchmark Rs +532, intramonth Rs +346, oracle Rs +323, random_hold Rs +251, snake_abs_exit Rs +240, snake_abs_exit_conv Rs +162, intraweek Rs +150, benchmark_smallcap Rs +126, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -127, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -254, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.