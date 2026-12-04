# Paper trading report

Updated 2026-12-04 15:13 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,175 | +13.59% | 0 | - | 236 |
| benchmark | 225,046 | +12.52% | 0 | - | 237 |
| intramonth | 216,095 | +8.05% | 0 | - | 235 |
| oracle | 213,146 | +6.57% | 0 | - | 233 |
| snake_abs_exit | 212,909 | +6.45% | 2 | 50% | 345 |
| random_hold | 210,911 | +5.46% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,562 | +5.28% | 3 | 67% | 414 |
| intraweek | 207,608 | +3.80% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,732 | +1.87% | 0 | - | 237 |
| snake_abs | 201,694 | +0.85% | 1 | 100% | 255 |
| snake_abs_conv | 201,504 | +0.75% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,896 | -1.05% | 19 | 42% | 3,269 |
| snake_anaconda | 193,652 | -3.17% | 3 | 33% | 374 |
| snake_viper_tick | 193,311 | -3.34% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,581 (-5.21%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,593 | +2.21% |
| snake_abs_exit_conv | +3,126 | +1.51% |
| snake_anaconda | +1,765 | +0.92% |
| snake_abs_conv | +1,533 | +0.77% |
| snake_abs | +1,519 | +0.76% |
| oracle | +1,156 | +0.55% |
| benchmark | +1,086 | +0.48% |
| unified | +334 | +0.15% |
| intramonth | +68 | +0.03% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| random_hold | -40 | -0.02% |
| intraweek | -195 | -0.09% |
| benchmark_smallcap | -572 | -0.28% |
| gold | -1,743 | -1.02% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,219 | -2.14% |
| snake_viper_wild | -4,371 | -2.16% |

Average per day so far: unified Rs +578, benchmark Rs +533, intramonth Rs +342, snake_abs_exit Rs +293, oracle Rs +280, snake_abs_exit_conv Rs +240, random_hold Rs +232, intraweek Rs +162, benchmark_smallcap Rs +87, snake_abs Rs +38, snake_abs_conv Rs +34, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -54, snake_anaconda Rs -151, snake_viper_tick Rs -186, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.