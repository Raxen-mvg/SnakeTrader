# Paper trading report

Updated 2026-12-04 15:25 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,246 | +13.62% | 0 | - | 236 |
| benchmark | 224,778 | +12.39% | 0 | - | 237 |
| intramonth | 216,232 | +8.12% | 0 | - | 235 |
| oracle | 213,059 | +6.53% | 0 | - | 233 |
| snake_abs_exit | 212,470 | +6.24% | 2 | 50% | 345 |
| random_hold | 211,222 | +5.61% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,179 | +5.09% | 3 | 67% | 414 |
| intraweek | 207,948 | +3.97% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,867 | +1.93% | 0 | - | 237 |
| snake_abs | 201,380 | +0.69% | 1 | 100% | 255 |
| snake_abs_conv | 201,193 | +0.60% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,453 | -1.27% | 19 | 42% | 3,269 |
| snake_anaconda | 193,334 | -3.33% | 3 | 33% | 374 |
| snake_viper_tick | 192,886 | -3.56% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,591 | -15.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,656 (-5.17%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,154 | +1.99% |
| snake_abs_exit_conv | +2,743 | +1.32% |
| snake_anaconda | +1,447 | +0.75% |
| snake_abs_conv | +1,222 | +0.61% |
| snake_abs | +1,205 | +0.60% |
| oracle | +1,069 | +0.50% |
| benchmark | +819 | +0.36% |
| unified | +405 | +0.18% |
| random_hold | +270 | +0.13% |
| intramonth | +206 | +0.10% |
| intraweek | +145 | +0.07% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -437 | -0.21% |
| gold | -1,792 | -1.05% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,644 | -2.35% |
| snake_viper_wild | -4,815 | -2.38% |

Average per day so far: unified Rs +580, benchmark Rs +527, intramonth Rs +345, snake_abs_exit Rs +283, oracle Rs +278, random_hold Rs +239, snake_abs_exit_conv Rs +231, intraweek Rs +169, benchmark_smallcap Rs +90, snake_abs Rs +31, snake_abs_conv Rs +27, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -65, snake_anaconda Rs -159, snake_viper_tick Rs -198, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -668

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.