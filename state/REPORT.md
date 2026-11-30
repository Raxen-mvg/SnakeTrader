# Paper trading report

Updated 2026-11-30 09:54 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,223 | +13.11% | 0 | - | 236 |
| benchmark | 225,153 | +12.58% | 0 | - | 237 |
| intramonth | 213,728 | +6.86% | 0 | - | 235 |
| oracle | 213,393 | +6.70% | 0 | - | 233 |
| random_hold | 211,652 | +5.83% | 14 | 71% | 1,093 |
| intraweek | 208,464 | +4.23% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,489 | +3.75% | 2 | 50% | 345 |
| snake_abs_exit | 206,655 | +3.33% | 2 | 50% | 345 |
| benchmark_smallcap | 203,744 | +1.87% | 0 | - | 237 |
| snake_abs | 201,054 | +0.53% | 1 | 100% | 255 |
| snake_abs_conv | 200,887 | +0.44% | 1 | 100% | 255 |
| nifty_calls | 200,757 | +0.38% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,239 | -2.38% | 17 | 47% | 2,973 |
| snake_anaconda | 194,210 | -2.90% | 3 | 33% | 374 |
| snake_viper_tick | 190,617 | -4.69% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,824 | -15.09% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,434 (-4.78%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| unified | +2,757 | +1.23% |
| intramonth | +2,566 | +1.22% |
| snake_viper_wild | +2,383 | +1.24% |
| snake_abs_exit | +2,361 | +1.16% |
| benchmark_smallcap | +2,298 | +1.14% |
| oracle | +1,793 | +0.85% |
| benchmark | +1,714 | +0.77% |
| snake_abs_conv | +1,374 | +0.69% |
| snake_abs | +1,351 | +0.68% |
| snake_anaconda | +1,185 | +0.61% |
| snake_viper_tick | +1,040 | +0.55% |
| snake_abs_exit_conv | +954 | +0.46% |
| intraweek | +568 | +0.27% |
| random_hold | +286 | +0.14% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -806 | -0.47% |
| nifty_calls | -1,079 | -0.54% |

Average per day so far: unified Rs +610, benchmark Rs +585, intramonth Rs +319, oracle Rs +311, random_hold Rs +271, intraweek Rs +197, snake_abs_exit_conv Rs +187, snake_abs_exit Rs +166, benchmark_smallcap Rs +96, snake_abs Rs +26, snake_abs_conv Rs +22, nifty_calls Rs +18, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -136, snake_anaconda Rs -152, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -293, gold Rs -702

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.