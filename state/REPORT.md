# Paper trading report

Updated 2026-12-11 12:55 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,040 | +13.02% | 0 | - | 237 |
| unified | 221,459 | +10.73% | 0 | - | 236 |
| oracle | 216,106 | +8.05% | 1 | 0% | 279 |
| intramonth | 212,614 | +6.31% | 0 | - | 235 |
| random_hold | 212,028 | +6.01% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,264 | +5.63% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,961 | +3.98% | 3 | 67% | 414 |
| intraweek | 207,071 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,721 | +1.86% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,511 | -0.24% | 1 | 100% | 255 |
| snake_abs_conv | 199,338 | -0.33% | 1 | 100% | 255 |
| snake_anaconda | 192,959 | -3.52% | 3 | 33% | 374 |
| snake_viper_wild | 191,612 | -4.19% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,180 | -6.41% | 18 | 39% | 3,056 |
| gold | 169,676 | -15.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,348 (-5.83%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,570 | +1.36% |
| snake_viper_tick | +2,483 | +1.34% |
| benchmark | +1,033 | +0.46% |
| intraweek | +338 | +0.16% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -53 | -0.03% |
| snake_abs_exit_conv | -163 | -0.08% |
| random_hold | -523 | -0.25% |
| snake_anaconda | -777 | -0.40% |
| oracle | -891 | -0.41% |
| benchmark_smallcap | -908 | -0.44% |
| snake_abs | -929 | -0.46% |
| snake_abs_conv | -944 | -0.47% |
| gold | -3,699 | -2.13% |
| intramonth | -3,900 | -1.80% |
| unified | -4,489 | -1.99% |

Average per day so far: benchmark Rs +501, unified Rs +413, oracle Rs +310, intramonth Rs +243, random_hold Rs +231, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +162, intraweek Rs +136, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -10, snake_abs_conv Rs -14, snake_anaconda Rs -150, snake_viper_wild Rs -191, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -313, gold Rs -583

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.