# Paper trading report

Updated 2026-12-11 15:04 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,377 | +13.19% | 0 | - | 237 |
| unified | 222,373 | +11.19% | 0 | - | 236 |
| oracle | 215,683 | +7.84% | 1 | 0% | 279 |
| random_hold | 212,852 | +6.43% | 16 | 69% | 1,247 |
| intramonth | 212,676 | +6.34% | 0 | - | 235 |
| snake_abs_exit | 210,350 | +5.17% | 2 | 50% | 345 |
| intraweek | 207,767 | +3.88% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,641 | +3.32% | 3 | 67% | 414 |
| benchmark_smallcap | 203,979 | +1.99% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,415 | -0.79% | 1 | 100% | 255 |
| snake_abs_conv | 198,252 | -0.87% | 1 | 100% | 255 |
| snake_anaconda | 192,275 | -3.86% | 3 | 33% | 374 |
| snake_viper_wild | 189,702 | -5.15% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,317 | -7.34% | 18 | 39% | 3,056 |
| gold | 171,518 | -14.24% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,652 (-5.67%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,369 | +0.61% |
| intraweek | +1,034 | +0.50% |
| snake_viper_wild | +660 | +0.35% |
| snake_viper_tick | +619 | +0.34% |
| random_hold | +301 | +0.14% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -650 | -0.32% |
| snake_abs_exit | -967 | -0.46% |
| oracle | -1,315 | -0.61% |
| snake_anaconda | -1,461 | -0.75% |
| snake_abs_exit_conv | -1,483 | -0.71% |
| gold | -1,858 | -1.07% |
| snake_abs | -2,025 | -1.01% |
| snake_abs_conv | -2,030 | -1.01% |
| unified | -3,574 | -1.58% |
| intramonth | -3,837 | -1.77% |

Average per day so far: benchmark Rs +507, unified Rs +430, oracle Rs +302, random_hold Rs +247, intramonth Rs +244, snake_abs_exit Rs +211, intraweek Rs +149, snake_abs_exit_conv Rs +136, benchmark_smallcap Rs +83, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -32, snake_abs_conv Rs -36, snake_anaconda Rs -164, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -234, snake Rs -238, snake_viper_tick Rs -358, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.