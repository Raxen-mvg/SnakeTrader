# Paper trading report

Updated 2026-12-01 15:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 227,088 | +13.54% | 0 | - | 237 |
| unified | 226,689 | +13.34% | 0 | - | 236 |
| intramonth | 213,807 | +6.90% | 0 | - | 235 |
| oracle | 212,843 | +6.42% | 0 | - | 233 |
| random_hold | 211,929 | +5.96% | 15 | 73% | 1,219 |
| intraweek | 208,431 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,371 | +4.18% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,602 | +3.80% | 3 | 67% | 385 |
| nifty_calls | 206,084 | +3.04% | 3 | 33% | 231 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| snake_abs | 201,296 | +0.65% | 1 | 100% | 255 |
| snake_abs_conv | 201,099 | +0.55% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,958 | -0.02% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,241 | -2.38% | 16 | 44% | 2,768 |
| snake_anaconda | 192,903 | -3.55% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,805 | -15.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,225 (-4.89%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,372 | +2.14% |
| snake_viper_wild | +4,328 | +2.21% |
| snake_viper_tick | +4,248 | +2.22% |
| snake_abs | +2,449 | +1.23% |
| snake_abs_conv | +2,436 | +1.23% |
| snake_abs_exit_conv | +2,419 | +1.18% |
| benchmark_smallcap | +2,130 | +1.05% |
| snake_anaconda | +1,493 | +0.78% |
| random_hold | +1,389 | +0.66% |
| intraweek | +687 | +0.33% |
| benchmark | +558 | +0.25% |
| unified | +523 | +0.23% |
| gold | +411 | +0.24% |
| intramonth | +407 | +0.19% |
| oracle | +247 | +0.12% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,432 | -0.69% |

Average per day so far: benchmark Rs +616, unified Rs +607, intramonth Rs +314, oracle Rs +292, random_hold Rs +271, snake_abs_exit Rs +204, intraweek Rs +192, snake_abs_exit_conv Rs +185, nifty_calls Rs +138, benchmark_smallcap Rs +132, snake_abs Rs +31, snake_abs_conv Rs +27, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -182, snake_nonews Rs -264, snake Rs -282, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.