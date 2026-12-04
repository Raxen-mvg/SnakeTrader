# Paper trading report

Updated 2026-12-04 13:25 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,165 | +13.58% | 0 | - | 236 |
| benchmark | 224,610 | +12.30% | 0 | - | 237 |
| intramonth | 215,876 | +7.94% | 0 | - | 235 |
| snake_abs_exit | 213,889 | +6.94% | 2 | 50% | 345 |
| oracle | 212,914 | +6.46% | 0 | - | 233 |
| random_hold | 211,622 | +5.81% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,166 | +5.58% | 3 | 67% | 414 |
| intraweek | 207,771 | +3.89% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,914 | +1.46% | 0 | - | 237 |
| snake_abs | 202,200 | +1.10% | 1 | 100% | 255 |
| snake_abs_conv | 202,021 | +1.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,018 | -0.99% | 19 | 42% | 3,269 |
| snake_anaconda | 194,776 | -2.61% | 3 | 33% | 374 |
| snake_viper_tick | 193,406 | -3.30% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,411 | -15.79% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,529 (-5.24%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,573 | +2.67% |
| snake_abs_exit_conv | +3,730 | +1.80% |
| snake_anaconda | +2,889 | +1.50% |
| snake_abs_conv | +2,050 | +1.02% |
| snake_abs | +2,025 | +1.01% |
| oracle | +924 | +0.44% |
| random_hold | +671 | +0.32% |
| benchmark | +650 | +0.29% |
| unified | +324 | +0.14% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -31 | -0.01% |
| intramonth | -151 | -0.07% |
| benchmark_smallcap | -1,390 | -0.68% |
| gold | -1,973 | -1.16% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,124 | -2.09% |
| snake_viper_wild | -4,249 | -2.10% |

Average per day so far: unified Rs +578, benchmark Rs +524, intramonth Rs +338, snake_abs_exit Rs +316, oracle Rs +275, snake_abs_exit_conv Rs +254, random_hold Rs +247, intraweek Rs +165, benchmark_smallcap Rs +68, snake_abs Rs +49, snake_abs_conv Rs +46, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -51, snake_anaconda Rs -124, snake_viper_tick Rs -183, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -672

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.