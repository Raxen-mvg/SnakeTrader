# Paper trading report

Updated 2026-11-30 13:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,339 | +13.17% | 0 | - | 237 |
| unified | 225,916 | +12.96% | 0 | - | 236 |
| intramonth | 213,154 | +6.58% | 0 | - | 235 |
| oracle | 212,749 | +6.38% | 0 | - | 233 |
| random_hold | 210,761 | +5.38% | 14 | 71% | 1,093 |
| intraweek | 207,524 | +3.76% | 45 | 51% | 4,937 |
| nifty_calls | 206,978 | +3.49% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,754 | +2.88% | 2 | 50% | 345 |
| snake_abs_exit | 204,807 | +2.40% | 2 | 50% | 345 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,617 | -0.19% | 1 | 100% | 255 |
| snake_abs_conv | 199,430 | -0.28% | 1 | 100% | 255 |
| snake_viper_wild | 195,697 | -2.15% | 17 | 47% | 2,973 |
| snake_anaconda | 192,087 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 191,057 | -4.47% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,805 | -15.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,738 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,142 | +2.55% |
| benchmark | +2,899 | +1.30% |
| snake_viper_wild | +2,842 | +1.47% |
| unified | +2,450 | +1.10% |
| intramonth | +1,992 | +0.94% |
| benchmark_smallcap | +1,827 | +0.91% |
| snake_viper_tick | +1,480 | +0.78% |
| oracle | +1,149 | +0.54% |
| snake_abs_exit | +514 | +0.25% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -83 | -0.04% |
| snake_abs | -87 | -0.04% |
| intraweek | -372 | -0.18% |
| random_hold | -604 | -0.29% |
| snake_abs_exit_conv | -782 | -0.38% |
| snake_anaconda | -938 | -0.49% |
| gold | -1,825 | -1.07% |

Average per day so far: benchmark Rs +613, unified Rs +603, intramonth Rs +306, oracle Rs +296, random_hold Rs +250, intraweek Rs +175, nifty_calls Rs +162, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +120, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -9, snake_abs_conv Rs -14, snake_viper_wild Rs -123, snake_anaconda Rs -208, snake_nonews Rs -270, snake_viper_tick Rs -279, snake Rs -289, gold Rs -725

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.