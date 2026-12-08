# Paper trading report

Updated 2026-12-08 14:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,751 | +14.38% | 0 | - | 236 |
| benchmark | 226,958 | +13.48% | 0 | - | 237 |
| intramonth | 217,444 | +8.72% | 0 | - | 235 |
| oracle | 217,401 | +8.70% | 0 | - | 233 |
| random_hold | 212,346 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,281 | +5.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,774 | +3.89% | 3 | 67% | 414 |
| intraweek | 206,947 | +3.47% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,022 | +2.51% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,663 | -0.67% | 1 | 100% | 255 |
| snake_abs_conv | 198,472 | -0.76% | 1 | 100% | 255 |
| snake_viper_wild | 196,654 | -1.67% | 19 | 42% | 3,269 |
| snake_anaconda | 192,355 | -3.82% | 3 | 33% | 374 |
| snake_viper_tick | 192,053 | -3.97% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,770 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,345 (-4.33%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,148 | +0.51% |
| snake_abs_exit | +516 | +0.24% |
| benchmark_smallcap | +504 | +0.25% |
| intramonth | +314 | +0.14% |
| oracle | +147 | +0.07% |
| unified | +144 | +0.06% |
| snake_anaconda | +106 | +0.06% |
| snake_viper_wild | +48 | +0.02% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_viper_tick | -9 | -0.01% |
| snake_abs_conv | -341 | -0.17% |
| snake_abs | -341 | -0.17% |
| random_hold | -567 | -0.27% |
| intraweek | -604 | -0.29% |
| snake_abs_exit_conv | -621 | -0.30% |
| gold | -674 | -0.39% |

Average per day so far: unified Rs +587, benchmark Rs +550, intramonth Rs +356, oracle Rs +355, random_hold Rs +252, snake_abs_exit Rs +245, snake_abs_exit_conv Rs +169, intraweek Rs +142, benchmark_smallcap Rs +112, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -82, snake_anaconda Rs -174, snake_viper_tick Rs -209, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.