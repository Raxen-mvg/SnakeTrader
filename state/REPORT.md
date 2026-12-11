# Paper trading report

Updated 2026-12-11 13:04 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| unified | 221,365 | +10.68% | 0 | - | 236 |
| oracle | 215,508 | +7.75% | 1 | 0% | 279 |
| intramonth | 212,466 | +6.23% | 0 | - | 235 |
| random_hold | 212,072 | +6.04% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,062 | +5.53% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,038 | +4.02% | 3 | 67% | 414 |
| intraweek | 207,072 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,732 | +1.87% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,428 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,254 | -0.37% | 1 | 100% | 255 |
| snake_anaconda | 192,749 | -3.63% | 3 | 33% | 374 |
| snake_viper_wild | 192,199 | -3.90% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,763 | -6.12% | 18 | 39% | 3,056 |
| gold | 169,759 | -15.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,211 (-5.89%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,157 | +1.67% |
| snake_viper_tick | +3,065 | +1.66% |
| benchmark | +956 | +0.42% |
| intraweek | +339 | +0.16% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -86 | -0.04% |
| snake_abs_exit | -255 | -0.12% |
| random_hold | -479 | -0.23% |
| benchmark_smallcap | -897 | -0.44% |
| snake_anaconda | -987 | -0.51% |
| snake_abs | -1,012 | -0.51% |
| snake_abs_conv | -1,027 | -0.51% |
| oracle | -1,489 | -0.69% |
| gold | -3,617 | -2.09% |
| intramonth | -4,047 | -1.87% |
| unified | -4,582 | -2.03% |

Average per day so far: benchmark Rs +499, unified Rs +411, oracle Rs +298, intramonth Rs +240, random_hold Rs +232, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +164, intraweek Rs +136, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -11, snake_abs_conv Rs -15, snake_anaconda Rs -154, snake_viper_wild Rs -177, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -298, gold Rs -582

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.