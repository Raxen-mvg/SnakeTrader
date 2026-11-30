# Paper trading report

Updated 2026-11-30 13:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,216 | +13.11% | 0 | - | 237 |
| unified | 225,914 | +12.96% | 0 | - | 236 |
| intramonth | 213,116 | +6.56% | 0 | - | 235 |
| oracle | 212,673 | +6.34% | 0 | - | 233 |
| random_hold | 210,767 | +5.38% | 14 | 71% | 1,093 |
| intraweek | 207,736 | +3.87% | 45 | 51% | 4,937 |
| nifty_calls | 206,628 | +3.31% | 3 | 33% | 231 |
| snake_abs_exit_conv | 206,069 | +3.03% | 2 | 50% | 345 |
| snake_abs_exit | 204,801 | +2.40% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,576 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,389 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 195,721 | -2.14% | 17 | 47% | 2,973 |
| snake_anaconda | 192,047 | -3.98% | 3 | 33% | 374 |
| snake_viper_tick | 191,081 | -4.46% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,789 | -15.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,745 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,792 | +2.37% |
| snake_viper_wild | +2,866 | +1.49% |
| benchmark | +2,777 | +1.24% |
| unified | +2,449 | +1.10% |
| intramonth | +1,954 | +0.93% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +1,503 | +0.79% |
| oracle | +1,073 | +0.51% |
| snake_abs_exit | +507 | +0.25% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -124 | -0.06% |
| snake_abs | -128 | -0.06% |
| intraweek | -160 | -0.08% |
| snake_abs_exit_conv | -466 | -0.23% |
| random_hold | -598 | -0.28% |
| snake_anaconda | -978 | -0.51% |
| gold | -1,841 | -1.08% |

Average per day so far: benchmark Rs +610, unified Rs +603, intramonth Rs +305, oracle Rs +295, random_hold Rs +250, intraweek Rs +180, nifty_calls Rs +154, snake_abs_exit_conv Rs +152, snake_abs_exit Rs +120, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -10, snake_abs_conv Rs -15, snake_viper_wild Rs -122, snake_anaconda Rs -209, snake_nonews Rs -270, snake_viper_tick Rs -279, snake Rs -289, gold Rs -726

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.