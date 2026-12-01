# Paper trading report

Updated 2026-12-01 12:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,063 | +13.03% | 0 | - | 237 |
| unified | 225,967 | +12.98% | 0 | - | 236 |
| intramonth | 213,049 | +6.52% | 0 | - | 235 |
| oracle | 212,048 | +6.02% | 0 | - | 233 |
| random_hold | 211,731 | +5.87% | 15 | 73% | 1,219 |
| intraweek | 209,002 | +4.50% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,489 | +3.74% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,921 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| nifty_calls | 201,683 | +0.84% | 3 | 33% | 231 |
| snake_abs | 200,275 | +0.14% | 1 | 100% | 255 |
| snake_abs_conv | 200,081 | +0.04% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,533 | -0.73% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,868 | -3.07% | 16 | 44% | 2,768 |
| snake_anaconda | 192,116 | -3.94% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,835 | -16.08% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,411 (-5.29%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,490 | +1.71% |
| snake_viper_wild | +2,903 | +1.48% |
| snake_viper_tick | +2,876 | +1.51% |
| snake_abs_exit_conv | +1,738 | +0.85% |
| benchmark_smallcap | +1,502 | +0.74% |
| snake_abs | +1,427 | +0.72% |
| snake_abs_conv | +1,419 | +0.71% |
| intraweek | +1,258 | +0.61% |
| random_hold | +1,191 | +0.57% |
| snake_anaconda | +706 | +0.37% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -199 | -0.09% |
| intramonth | -351 | -0.17% |
| benchmark | -467 | -0.21% |
| oracle | -548 | -0.26% |
| gold | -559 | -0.33% |
| nifty_calls | -5,833 | -2.81% |

Average per day so far: benchmark Rs +592, unified Rs +590, intramonth Rs +297, oracle Rs +274, random_hold Rs +267, intraweek Rs +205, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +116, nifty_calls Rs +38, snake_abs Rs +7, snake_abs_conv Rs +2, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -41, snake_viper_tick Rs -186, snake_anaconda Rs -202, snake_nonews Rs -264, snake Rs -282, gold Rs -731

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.