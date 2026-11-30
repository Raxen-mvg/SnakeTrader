# Paper trading report

Updated 2026-11-30 14:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,377 | +13.19% | 0 | - | 237 |
| unified | 225,819 | +12.91% | 0 | - | 236 |
| intramonth | 212,791 | +6.40% | 0 | - | 235 |
| oracle | 212,540 | +6.27% | 0 | - | 233 |
| random_hold | 210,610 | +5.30% | 14 | 71% | 1,093 |
| intraweek | 207,335 | +3.67% | 45 | 51% | 4,937 |
| nifty_calls | 206,762 | +3.38% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,490 | +2.75% | 2 | 50% | 345 |
| snake_abs_exit | 204,498 | +2.25% | 2 | 50% | 345 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,360 | -0.32% | 1 | 100% | 255 |
| snake_abs_conv | 199,172 | -0.41% | 1 | 100% | 255 |
| snake_viper_wild | 195,654 | -2.17% | 17 | 47% | 2,973 |
| snake_anaconda | 191,856 | -4.07% | 3 | 33% | 374 |
| snake_viper_tick | 191,015 | -4.49% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,871 | -15.56% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,569 (-5.22%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,926 | +2.44% |
| benchmark | +2,938 | +1.31% |
| snake_viper_wild | +2,799 | +1.45% |
| unified | +2,353 | +1.05% |
| benchmark_smallcap | +1,827 | +0.91% |
| intramonth | +1,630 | +0.77% |
| snake_viper_tick | +1,437 | +0.76% |
| oracle | +940 | +0.44% |
| snake_abs_exit | +205 | +0.10% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -341 | -0.17% |
| snake_abs | -343 | -0.17% |
| intraweek | -561 | -0.27% |
| random_hold | -755 | -0.36% |
| snake_abs_exit_conv | -1,045 | -0.51% |
| snake_anaconda | -1,168 | -0.60% |
| gold | -1,759 | -1.03% |

Average per day so far: benchmark Rs +613, unified Rs +600, intramonth Rs +297, oracle Rs +292, random_hold Rs +247, intraweek Rs +171, nifty_calls Rs +157, snake_abs_exit_conv Rs +137, snake_abs_exit Rs +112, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -16, snake_abs_conv Rs -21, snake_viper_wild Rs -124, snake_anaconda Rs -214, snake_nonews Rs -270, snake_viper_tick Rs -281, snake Rs -289, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.