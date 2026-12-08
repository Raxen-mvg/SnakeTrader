# Paper trading report

Updated 2026-12-08 13:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,906 | +14.45% | 0 | - | 236 |
| benchmark | 227,127 | +13.56% | 0 | - | 237 |
| oracle | 217,616 | +8.81% | 0 | - | 233 |
| intramonth | 217,526 | +8.76% | 0 | - | 235 |
| random_hold | 212,394 | +6.20% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,097 | +5.05% | 2 | 50% | 345 |
| intraweek | 206,924 | +3.46% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,557 | +3.28% | 3 | 67% | 414 |
| benchmark_smallcap | 205,425 | +2.71% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,707 | -1.15% | 1 | 100% | 255 |
| snake_abs_conv | 197,503 | -1.25% | 1 | 100% | 255 |
| snake_viper_wild | 196,952 | -1.52% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,345 | -3.83% | 18 | 39% | 3,056 |
| snake_anaconda | 191,126 | -4.44% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,786 | -13.11% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,491 (-4.25%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,316 | +0.58% |
| benchmark_smallcap | +908 | +0.44% |
| intramonth | +397 | +0.18% |
| oracle | +362 | +0.17% |
| snake_viper_wild | +346 | +0.18% |
| unified | +299 | +0.13% |
| snake_viper_tick | +282 | +0.15% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| random_hold | -519 | -0.24% |
| intraweek | -627 | -0.30% |
| gold | -658 | -0.38% |
| snake_abs_exit | -668 | -0.32% |
| snake_anaconda | -1,123 | -0.58% |
| snake_abs | -1,297 | -0.65% |
| snake_abs_conv | -1,310 | -0.66% |
| snake_abs_exit_conv | -1,838 | -0.88% |

Average per day so far: unified Rs +590, benchmark Rs +554, oracle Rs +360, intramonth Rs +358, random_hold Rs +253, snake_abs_exit Rs +220, snake_abs_exit_conv Rs +143, intraweek Rs +141, benchmark_smallcap Rs +121, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -49, snake_abs_conv Rs -54, snake_viper_wild Rs -74, snake_viper_tick Rs -201, snake_anaconda Rs -202, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.