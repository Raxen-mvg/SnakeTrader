# Paper trading report

Updated 2026-12-01 15:30 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,889 | +13.45% | 0 | - | 237 |
| unified | 226,781 | +13.39% | 0 | - | 236 |
| intramonth | 213,923 | +6.96% | 0 | - | 235 |
| oracle | 212,859 | +6.43% | 0 | - | 233 |
| random_hold | 212,379 | +6.19% | 15 | 73% | 1,219 |
| intraweek | 208,761 | +4.38% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,065 | +4.03% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,299 | +3.65% | 3 | 67% | 385 |
| nifty_calls | 206,084 | +3.04% | 3 | 33% | 231 |
| benchmark_smallcap | 204,999 | +2.50% | 0 | - | 237 |
| snake_abs | 201,133 | +0.57% | 1 | 100% | 255 |
| snake_abs_conv | 200,929 | +0.46% | 1 | 100% | 255 |
| snake_viper_wild | 200,094 | +0.05% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,372 | -2.31% | 16 | 44% | 2,768 |
| snake_anaconda | 192,651 | -3.67% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,706 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,306 (-4.85%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,463 | +2.28% |
| snake_viper_tick | +4,379 | +2.29% |
| snake_abs_exit | +4,066 | +1.99% |
| snake_abs | +2,285 | +1.15% |
| snake_abs_conv | +2,267 | +1.14% |
| snake_abs_exit_conv | +2,117 | +1.03% |
| benchmark_smallcap | +1,861 | +0.92% |
| random_hold | +1,839 | +0.87% |
| snake_anaconda | +1,240 | +0.65% |
| intraweek | +1,018 | +0.49% |
| unified | +615 | +0.27% |
| intramonth | +524 | +0.24% |
| benchmark | +360 | +0.16% |
| gold | +312 | +0.18% |
| oracle | +263 | +0.12% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,432 | -0.69% |

Average per day so far: benchmark Rs +611, unified Rs +609, intramonth Rs +316, oracle Rs +292, random_hold Rs +281, intraweek Rs +199, snake_abs_exit Rs +197, snake_abs_exit_conv Rs +178, nifty_calls Rs +138, benchmark_smallcap Rs +125, snake_abs Rs +27, snake_abs_conv Rs +23, snake_viper_wild Rs +3, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -140, snake_anaconda Rs -188, snake_nonews Rs -264, snake Rs -282, gold Rs -711

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.