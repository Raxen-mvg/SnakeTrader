# Paper trading report

Updated 2026-11-30 13:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,002 | +13.00% | 0 | - | 237 |
| unified | 225,405 | +12.70% | 0 | - | 236 |
| intramonth | 212,781 | +6.39% | 0 | - | 235 |
| oracle | 212,147 | +6.07% | 0 | - | 233 |
| random_hold | 210,682 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,216 | +3.61% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,219 | +2.61% | 2 | 50% | 345 |
| nifty_calls | 204,997 | +2.50% | 3 | 33% | 231 |
| snake_abs_exit | 204,198 | +2.10% | 2 | 50% | 345 |
| benchmark_smallcap | 203,239 | +1.62% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,812 | -0.59% | 1 | 100% | 255 |
| snake_abs_conv | 198,628 | -0.69% | 1 | 100% | 255 |
| snake_viper_wild | 195,068 | -2.47% | 17 | 47% | 2,973 |
| snake_anaconda | 191,630 | -4.18% | 3 | 33% | 374 |
| snake_viper_tick | 190,450 | -4.78% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,249 | -15.38% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,394 (-5.30%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,161 | +1.57% |
| benchmark | +2,563 | +1.15% |
| snake_viper_wild | +2,213 | +1.15% |
| unified | +1,939 | +0.87% |
| benchmark_smallcap | +1,794 | +0.89% |
| intramonth | +1,619 | +0.77% |
| snake_viper_tick | +872 | +0.46% |
| oracle | +547 | +0.26% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -95 | -0.05% |
| intraweek | -679 | -0.33% |
| random_hold | -683 | -0.32% |
| snake_abs_conv | -885 | -0.44% |
| snake_abs | -892 | -0.45% |
| snake_abs_exit_conv | -1,316 | -0.64% |
| gold | -1,381 | -0.81% |
| snake_anaconda | -1,394 | -0.72% |

Average per day so far: benchmark Rs +605, unified Rs +591, intramonth Rs +297, oracle Rs +282, random_hold Rs +248, intraweek Rs +168, snake_abs_exit_conv Rs +130, nifty_calls Rs +116, snake_abs_exit Rs +105, benchmark_smallcap Rs +83, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -141, snake_anaconda Rs -220, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -715

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.