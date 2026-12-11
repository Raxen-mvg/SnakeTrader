# Paper trading report

Updated 2026-12-11 13:07 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 221,337 | +10.67% | 0 | - | 236 |
| oracle | 215,508 | +7.75% | 1 | 0% | 279 |
| intramonth | 212,498 | +6.25% | 0 | - | 235 |
| random_hold | 212,159 | +6.08% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,977 | +5.49% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,961 | +3.98% | 3 | 67% | 414 |
| intraweek | 207,182 | +3.59% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,361 | -0.32% | 1 | 100% | 255 |
| snake_abs_conv | 199,185 | -0.41% | 1 | 100% | 255 |
| snake_anaconda | 192,681 | -3.66% | 3 | 33% | 374 |
| snake_viper_wild | 192,481 | -3.76% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,037 | -5.98% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,594 | -15.20% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,231 (-5.88%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,439 | +1.82% |
| snake_viper_tick | +3,339 | +1.81% |
| benchmark | +1,186 | +0.53% |
| intraweek | +449 | +0.22% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -163 | -0.08% |
| snake_abs_exit | -340 | -0.16% |
| random_hold | -392 | -0.18% |
| benchmark_smallcap | -874 | -0.43% |
| snake_anaconda | -1,055 | -0.54% |
| snake_abs | -1,079 | -0.54% |
| snake_abs_conv | -1,097 | -0.55% |
| oracle | -1,490 | -0.69% |
| gold | -3,781 | -2.18% |
| intramonth | -4,016 | -1.85% |
| unified | -4,611 | -2.04% |

Average per day so far: benchmark Rs +504, unified Rs +410, oracle Rs +298, intramonth Rs +240, random_hold Rs +234, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +162, intraweek Rs +138, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -13, snake_abs_conv Rs -17, snake_anaconda Rs -156, snake_viper_wild Rs -171, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -292, gold Rs -585

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.