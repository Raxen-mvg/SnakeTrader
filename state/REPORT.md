# Paper trading report

Updated 2026-12-11 14:01 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,239 | +13.12% | 0 | - | 237 |
| unified | 223,186 | +11.59% | 0 | - | 236 |
| oracle | 216,407 | +8.20% | 1 | 0% | 279 |
| intramonth | 213,465 | +6.73% | 0 | - | 235 |
| random_hold | 212,596 | +6.30% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,051 | +5.53% | 2 | 50% | 345 |
| intraweek | 207,816 | +3.91% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,569 | +3.79% | 3 | 67% | 414 |
| benchmark_smallcap | 204,080 | +2.04% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,470 | -0.27% | 1 | 100% | 255 |
| snake_abs_conv | 199,289 | -0.35% | 1 | 100% | 255 |
| snake_anaconda | 192,855 | -3.57% | 3 | 33% | 374 |
| snake_viper_wild | 191,449 | -4.28% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,018 | -6.49% | 18 | 39% | 3,056 |
| gold | 170,679 | -14.66% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,063 (-5.47%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,407 | +1.27% |
| snake_viper_tick | +2,320 | +1.26% |
| benchmark | +1,232 | +0.55% |
| intraweek | +1,083 | +0.52% |
| random_hold | +45 | +0.02% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -266 | -0.13% |
| benchmark_smallcap | -549 | -0.27% |
| snake_abs_exit_conv | -554 | -0.27% |
| oracle | -590 | -0.27% |
| snake_anaconda | -881 | -0.46% |
| snake_abs | -970 | -0.48% |
| snake_abs_conv | -992 | -0.49% |
| gold | -2,696 | -1.55% |
| unified | -2,761 | -1.22% |
| intramonth | -3,049 | -1.41% |

Average per day so far: benchmark Rs +505, unified Rs +446, oracle Rs +316, intramonth Rs +259, random_hold Rs +242, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +154, intraweek Rs +150, benchmark_smallcap Rs +85, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -11, snake_abs_conv Rs -15, snake_anaconda Rs -152, snake_viper_wild Rs -194, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -317, gold Rs -564

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.