# Paper trading report

Updated 2026-11-30 10:59 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,444 | +13.22% | 0 | - | 236 |
| benchmark | 225,352 | +12.68% | 0 | - | 237 |
| intramonth | 213,877 | +6.94% | 0 | - | 235 |
| oracle | 213,141 | +6.57% | 0 | - | 233 |
| random_hold | 210,740 | +5.37% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,875 | +4.44% | 2 | 50% | 345 |
| snake_abs_exit | 207,871 | +3.94% | 2 | 50% | 345 |
| intraweek | 207,058 | +3.53% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,340 | +1.67% | 0 | - | 237 |
| snake_abs | 202,192 | +1.10% | 1 | 100% | 255 |
| snake_abs_conv | 202,037 | +1.02% | 1 | 100% | 255 |
| nifty_calls | 201,962 | +0.98% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,901 | -0.55% | 17 | 47% | 2,973 |
| snake_anaconda | 195,384 | -2.31% | 3 | 33% | 374 |
| snake_viper_tick | 194,178 | -2.91% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,726 | -15.14% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,327 (-4.84%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +6,046 | +3.13% |
| snake_viper_tick | +4,600 | +2.43% |
| snake_abs_exit | +3,577 | +1.75% |
| unified | +2,978 | +1.33% |
| intramonth | +2,715 | +1.29% |
| snake_abs_conv | +2,524 | +1.26% |
| snake_abs | +2,488 | +1.25% |
| snake_anaconda | +2,360 | +1.22% |
| snake_abs_exit_conv | +2,340 | +1.13% |
| benchmark | +1,912 | +0.86% |
| benchmark_smallcap | +1,894 | +0.94% |
| oracle | +1,541 | +0.73% |
| nifty_calls | +126 | +0.06% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| random_hold | -625 | -0.30% |
| intraweek | -837 | -0.40% |
| gold | -904 | -0.53% |

Average per day so far: unified Rs +615, benchmark Rs +590, intramonth Rs +323, oracle Rs +306, random_hold Rs +250, snake_abs_exit_conv Rs +222, snake_abs_exit Rs +197, intraweek Rs +164, benchmark_smallcap Rs +86, snake_abs Rs +53, snake_abs_conv Rs +51, nifty_calls Rs +46, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -31, snake_anaconda Rs -121, snake_viper_tick Rs -182, snake_nonews Rs -270, snake Rs -289, gold Rs -704

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.