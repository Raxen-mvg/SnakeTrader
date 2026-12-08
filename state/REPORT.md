# Paper trading report

Updated 2026-12-08 14:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,722 | +14.36% | 0 | - | 236 |
| benchmark | 226,928 | +13.46% | 0 | - | 237 |
| oracle | 217,483 | +8.74% | 0 | - | 233 |
| intramonth | 217,388 | +8.69% | 0 | - | 235 |
| random_hold | 212,280 | +6.14% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,293 | +5.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,785 | +3.89% | 3 | 67% | 414 |
| intraweek | 206,911 | +3.46% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,977 | +2.49% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,541 | -0.73% | 1 | 100% | 255 |
| snake_abs_conv | 198,352 | -0.82% | 1 | 100% | 255 |
| snake_viper_wild | 196,645 | -1.68% | 19 | 42% | 3,269 |
| snake_anaconda | 192,371 | -3.81% | 3 | 33% | 374 |
| snake_viper_tick | 192,045 | -3.98% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,770 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,330 (-4.33%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,117 | +0.49% |
| snake_abs_exit | +527 | +0.25% |
| benchmark_smallcap | +460 | +0.23% |
| intramonth | +258 | +0.12% |
| oracle | +230 | +0.11% |
| snake_anaconda | +123 | +0.06% |
| unified | +115 | +0.05% |
| snake_viper_wild | +39 | +0.02% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_viper_tick | -17 | -0.01% |
| snake_abs_conv | -461 | -0.23% |
| snake_abs | -463 | -0.23% |
| snake_abs_exit_conv | -610 | -0.29% |
| random_hold | -633 | -0.30% |
| intraweek | -640 | -0.31% |
| gold | -674 | -0.39% |

Average per day so far: unified Rs +586, benchmark Rs +550, oracle Rs +357, intramonth Rs +355, random_hold Rs +251, snake_abs_exit Rs +245, snake_abs_exit_conv Rs +169, intraweek Rs +141, benchmark_smallcap Rs +111, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -31, snake_abs_conv Rs -36, snake_viper_wild Rs -82, snake_anaconda Rs -173, snake_viper_tick Rs -209, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.