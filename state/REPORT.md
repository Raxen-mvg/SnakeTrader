# Paper trading report

Updated 2026-12-11 13:40 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,254 | +13.13% | 0 | - | 237 |
| unified | 221,752 | +10.88% | 0 | - | 236 |
| oracle | 215,529 | +7.76% | 1 | 0% | 279 |
| intramonth | 212,784 | +6.39% | 0 | - | 235 |
| random_hold | 212,768 | +6.38% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,921 | +5.46% | 2 | 50% | 345 |
| intraweek | 207,927 | +3.96% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,344 | +3.67% | 3 | 67% | 414 |
| benchmark_smallcap | 203,889 | +1.95% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,351 | -0.33% | 1 | 100% | 255 |
| snake_abs_conv | 199,174 | -0.41% | 1 | 100% | 255 |
| snake_anaconda | 192,513 | -3.74% | 3 | 33% | 374 |
| snake_viper_wild | 190,952 | -4.52% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,532 | -6.73% | 18 | 39% | 3,056 |
| gold | 170,992 | -14.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,501 (-5.75%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,910 | +1.01% |
| snake_viper_tick | +1,835 | +0.99% |
| benchmark | +1,247 | +0.55% |
| intraweek | +1,193 | +0.58% |
| random_hold | +217 | +0.10% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -396 | -0.19% |
| benchmark_smallcap | -740 | -0.36% |
| snake_abs_exit_conv | -780 | -0.38% |
| snake_abs | -1,089 | -0.54% |
| snake_abs_conv | -1,108 | -0.55% |
| snake_anaconda | -1,223 | -0.63% |
| oracle | -1,468 | -0.68% |
| gold | -2,384 | -1.38% |
| intramonth | -3,730 | -1.72% |
| unified | -4,196 | -1.86% |

Average per day so far: benchmark Rs +505, unified Rs +418, oracle Rs +299, intramonth Rs +246, random_hold Rs +246, snake_abs_exit Rs +223, intraweek Rs +152, snake_abs_exit_conv Rs +150, benchmark_smallcap Rs +81, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -13, snake_abs_conv Rs -17, snake_anaconda Rs -159, nifty_calls Rs -203, snake_viper_wild Rs -206, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -328, gold Rs -558

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.