# Paper trading report

Updated 2026-12-01 15:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,920 | +13.46% | 0 | - | 237 |
| unified | 226,263 | +13.13% | 0 | - | 236 |
| intramonth | 213,483 | +6.74% | 0 | - | 235 |
| oracle | 212,678 | +6.34% | 0 | - | 233 |
| random_hold | 212,653 | +6.33% | 15 | 73% | 1,219 |
| intraweek | 208,644 | +4.32% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,866 | +3.93% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,151 | +3.58% | 3 | 67% | 385 |
| nifty_calls | 206,084 | +3.04% | 3 | 33% | 231 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| snake_abs | 201,038 | +0.52% | 1 | 100% | 255 |
| snake_abs_conv | 200,831 | +0.41% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,949 | -0.03% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,232 | -2.38% | 16 | 44% | 2,768 |
| snake_anaconda | 192,487 | -3.76% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,427 | -15.79% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,167 (-4.92%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,318 | +2.21% |
| snake_viper_tick | +4,239 | +2.22% |
| snake_abs_exit | +3,867 | +1.90% |
| snake_abs | +2,190 | +1.10% |
| snake_abs_conv | +2,169 | +1.09% |
| benchmark_smallcap | +2,130 | +1.05% |
| random_hold | +2,114 | +1.00% |
| snake_abs_exit_conv | +1,968 | +0.96% |
| snake_anaconda | +1,076 | +0.56% |
| intraweek | +900 | +0.43% |
| benchmark | +390 | +0.17% |
| unified | +97 | +0.04% |
| intramonth | +84 | +0.04% |
| oracle | +81 | +0.04% |
| gold | +33 | +0.02% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,432 | -0.69% |

Average per day so far: benchmark Rs +612, unified Rs +597, intramonth Rs +306, oracle Rs +288, random_hold Rs +288, intraweek Rs +196, snake_abs_exit Rs +192, snake_abs_exit_conv Rs +174, nifty_calls Rs +138, benchmark_smallcap Rs +132, snake_abs Rs +25, snake_abs_conv Rs +20, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -193, snake_nonews Rs -264, snake Rs -282, gold Rs -718

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.