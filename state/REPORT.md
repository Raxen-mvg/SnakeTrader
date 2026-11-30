# Paper trading report

Updated 2026-11-30 14:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,117 | +13.06% | 0 | - | 237 |
| unified | 225,697 | +12.85% | 0 | - | 236 |
| intramonth | 212,833 | +6.42% | 0 | - | 235 |
| oracle | 212,549 | +6.27% | 0 | - | 233 |
| random_hold | 210,687 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,318 | +3.66% | 45 | 51% | 4,937 |
| nifty_calls | 205,951 | +2.98% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,692 | +2.85% | 2 | 50% | 345 |
| snake_abs_exit | 204,703 | +2.35% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,554 | -0.22% | 1 | 100% | 255 |
| snake_abs_conv | 199,369 | -0.32% | 1 | 100% | 255 |
| snake_viper_wild | 195,683 | -2.16% | 17 | 47% | 2,973 |
| snake_anaconda | 192,054 | -3.97% | 3 | 33% | 374 |
| snake_viper_tick | 191,043 | -4.48% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,542 | -15.73% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,594 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,115 | +2.04% |
| snake_viper_wild | +2,827 | +1.47% |
| benchmark | +2,678 | +1.20% |
| unified | +2,232 | +1.00% |
| benchmark_smallcap | +1,850 | +0.92% |
| intramonth | +1,672 | +0.79% |
| snake_viper_tick | +1,465 | +0.77% |
| oracle | +949 | +0.45% |
| snake_abs_exit | +410 | +0.20% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -144 | -0.07% |
| snake_abs | -150 | -0.07% |
| intraweek | -578 | -0.28% |
| random_hold | -679 | -0.32% |
| snake_abs_exit_conv | -843 | -0.41% |
| snake_anaconda | -970 | -0.50% |
| gold | -2,088 | -1.22% |

Average per day so far: benchmark Rs +607, unified Rs +598, intramonth Rs +298, oracle Rs +292, random_hold Rs +249, intraweek Rs +170, snake_abs_exit_conv Rs +142, nifty_calls Rs +138, snake_abs_exit Rs +118, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -11, snake_abs_conv Rs -16, snake_viper_wild Rs -123, snake_anaconda Rs -209, snake_nonews Rs -270, snake_viper_tick Rs -280, snake Rs -289, gold Rs -732

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.