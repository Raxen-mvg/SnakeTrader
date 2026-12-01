# Paper trading report

Updated 2026-12-01 12:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,407 | +13.20% | 0 | - | 237 |
| unified | 226,201 | +13.10% | 0 | - | 236 |
| intramonth | 213,179 | +6.59% | 0 | - | 235 |
| oracle | 212,552 | +6.28% | 0 | - | 233 |
| random_hold | 211,381 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,684 | +4.34% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,465 | +3.73% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,925 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| nifty_calls | 203,804 | +1.90% | 3 | 33% | 231 |
| snake_abs | 200,247 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,053 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,954 | -0.02% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,242 | -2.38% | 16 | 44% | 2,768 |
| snake_anaconda | 192,317 | -3.84% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,671 | -16.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,664 (-5.17%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,323 | +2.21% |
| snake_viper_tick | +4,249 | +2.23% |
| snake_abs_exit | +3,466 | +1.70% |
| snake_abs_exit_conv | +1,742 | +0.85% |
| benchmark_smallcap | +1,502 | +0.74% |
| snake_abs | +1,400 | +0.70% |
| snake_abs_conv | +1,391 | +0.70% |
| intraweek | +940 | +0.45% |
| snake_anaconda | +907 | +0.47% |
| random_hold | +842 | +0.40% |
| unified | +34 | +0.01% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -45 | -0.02% |
| benchmark | -122 | -0.05% |
| intramonth | -221 | -0.10% |
| gold | -723 | -0.43% |
| nifty_calls | -3,712 | -1.79% |

Average per day so far: benchmark Rs +600, unified Rs +595, intramonth Rs +300, oracle Rs +285, random_hold Rs +259, intraweek Rs +197, snake_abs_exit Rs +182, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +116, nifty_calls Rs +86, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -735

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.