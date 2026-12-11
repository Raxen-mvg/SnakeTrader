# Paper trading report

Updated 2026-12-11 13:16 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,178 | +13.09% | 0 | - | 237 |
| unified | 221,715 | +10.86% | 0 | - | 236 |
| oracle | 215,809 | +7.91% | 1 | 0% | 279 |
| intramonth | 212,810 | +6.41% | 0 | - | 235 |
| random_hold | 212,611 | +6.31% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,094 | +5.55% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,024 | +4.01% | 3 | 67% | 414 |
| intraweek | 207,590 | +3.79% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,406 | -0.30% | 1 | 100% | 255 |
| snake_abs_conv | 199,231 | -0.39% | 1 | 100% | 255 |
| snake_viper_wild | 192,860 | -3.57% | 19 | 42% | 3,269 |
| snake_anaconda | 192,837 | -3.58% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,402 | -5.80% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,726 | -15.14% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,498 (-5.75%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,818 | +2.02% |
| snake_viper_tick | +3,704 | +2.01% |
| benchmark | +1,170 | +0.52% |
| intraweek | +857 | +0.41% |
| random_hold | +60 | +0.03% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -100 | -0.05% |
| snake_abs_exit | -223 | -0.11% |
| benchmark_smallcap | -874 | -0.43% |
| snake_anaconda | -899 | -0.46% |
| snake_abs | -1,034 | -0.52% |
| snake_abs_conv | -1,050 | -0.53% |
| oracle | -1,188 | -0.55% |
| gold | -3,650 | -2.10% |
| intramonth | -3,704 | -1.71% |
| unified | -4,232 | -1.87% |

Average per day so far: benchmark Rs +503, unified Rs +418, oracle Rs +304, intramonth Rs +246, random_hold Rs +243, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +164, intraweek Rs +146, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_anaconda Rs -152, snake_viper_wild Rs -162, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -283, gold Rs -582

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.