# Paper trading report

Updated 2026-12-11 13:43 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,270 | +13.13% | 0 | - | 237 |
| unified | 221,770 | +10.88% | 0 | - | 236 |
| oracle | 215,720 | +7.86% | 1 | 0% | 279 |
| intramonth | 212,792 | +6.40% | 0 | - | 235 |
| random_hold | 212,657 | +6.33% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,936 | +5.47% | 2 | 50% | 345 |
| intraweek | 207,851 | +3.93% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,287 | +3.64% | 3 | 67% | 414 |
| benchmark_smallcap | 203,800 | +1.90% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,413 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,237 | -0.38% | 1 | 100% | 255 |
| snake_anaconda | 192,576 | -3.71% | 3 | 33% | 374 |
| snake_viper_wild | 190,633 | -4.68% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,221 | -6.89% | 18 | 39% | 3,056 |
| gold | 170,712 | -14.64% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,505 (-5.75%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,592 | +0.84% |
| snake_viper_tick | +1,523 | +0.82% |
| benchmark | +1,262 | +0.56% |
| intraweek | +1,118 | +0.54% |
| random_hold | +106 | +0.05% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -381 | -0.18% |
| benchmark_smallcap | -830 | -0.41% |
| snake_abs_exit_conv | -837 | -0.40% |
| snake_abs | -1,027 | -0.51% |
| snake_abs_conv | -1,044 | -0.52% |
| snake_anaconda | -1,160 | -0.60% |
| oracle | -1,278 | -0.59% |
| gold | -2,663 | -1.54% |
| intramonth | -3,722 | -1.72% |
| unified | -4,177 | -1.85% |

Average per day so far: benchmark Rs +505, unified Rs +419, oracle Rs +302, intramonth Rs +246, random_hold Rs +243, snake_abs_exit Rs +223, intraweek Rs +151, snake_abs_exit_conv Rs +149, benchmark_smallcap Rs +79, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_anaconda Rs -158, nifty_calls Rs -203, snake_viper_wild Rs -213, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -336, gold Rs -563

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.