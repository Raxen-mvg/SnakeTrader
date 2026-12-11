# Paper trading report

Updated 2026-12-11 12:58 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,155 | +13.08% | 0 | - | 237 |
| unified | 221,339 | +10.67% | 0 | - | 236 |
| oracle | 216,080 | +8.04% | 1 | 0% | 279 |
| intramonth | 212,498 | +6.25% | 0 | - | 235 |
| random_hold | 212,174 | +6.09% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,255 | +5.63% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,061 | +4.03% | 3 | 67% | 414 |
| intraweek | 207,192 | +3.60% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,721 | +1.86% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,503 | -0.25% | 1 | 100% | 255 |
| snake_abs_conv | 199,329 | -0.34% | 1 | 100% | 255 |
| snake_anaconda | 192,951 | -3.52% | 3 | 33% | 374 |
| snake_viper_wild | 191,947 | -4.03% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,509 | -6.25% | 18 | 39% | 3,056 |
| gold | 169,627 | -15.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,322 (-5.84%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,906 | +1.54% |
| snake_viper_tick | +2,812 | +1.52% |
| benchmark | +1,148 | +0.51% |
| intraweek | +459 | +0.22% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -62 | -0.03% |
| snake_abs_exit_conv | -63 | -0.03% |
| random_hold | -378 | -0.18% |
| snake_anaconda | -785 | -0.41% |
| benchmark_smallcap | -908 | -0.44% |
| oracle | -917 | -0.42% |
| snake_abs | -937 | -0.47% |
| snake_abs_conv | -952 | -0.47% |
| gold | -3,748 | -2.16% |
| intramonth | -4,016 | -1.85% |
| unified | -4,608 | -2.04% |

Average per day so far: benchmark Rs +503, unified Rs +410, oracle Rs +309, intramonth Rs +240, random_hold Rs +234, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +165, intraweek Rs +138, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -10, snake_abs_conv Rs -14, snake_anaconda Rs -150, snake_viper_wild Rs -183, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -305, gold Rs -584

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.