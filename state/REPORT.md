# Paper trading report

Updated 2026-12-07 11:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,328 | +14.16% | 0 | - | 236 |
| benchmark | 225,084 | +12.54% | 0 | - | 237 |
| intramonth | 216,567 | +8.28% | 0 | - | 235 |
| oracle | 216,377 | +8.19% | 0 | - | 233 |
| random_hold | 213,309 | +6.65% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,052 | +5.03% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,194 | +4.10% | 3 | 67% | 414 |
| intraweek | 207,470 | +3.73% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,934 | +1.97% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,113 | -0.44% | 1 | 100% | 255 |
| snake_abs_conv | 198,930 | -0.54% | 1 | 100% | 255 |
| snake_viper_wild | 197,026 | -1.49% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,498 | -3.75% | 18 | 39% | 3,056 |
| snake_anaconda | 192,056 | -3.97% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,767 | -13.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,905 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,143 | +2.46% |
| oracle | +3,122 | +1.46% |
| random_hold | +2,341 | +1.11% |
| unified | +1,161 | +0.51% |
| intramonth | +480 | +0.22% |
| benchmark | +161 | +0.07% |
| benchmark_smallcap | +146 | +0.07% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -212 | -0.10% |
| snake_viper_tick | -1,151 | -0.59% |
| snake_viper_wild | -1,212 | -0.61% |
| snake_anaconda | -1,580 | -0.82% |
| snake_abs_exit_conv | -2,427 | -1.15% |
| snake_abs_conv | -2,475 | -1.23% |
| snake_abs | -2,479 | -1.23% |
| snake_abs_exit | -2,762 | -1.30% |

Average per day so far: unified Rs +590, benchmark Rs +523, intramonth Rs +345, oracle Rs +341, random_hold Rs +277, snake_abs_exit Rs +223, snake_abs_exit_conv Rs +182, intraweek Rs +156, benchmark_smallcap Rs +89, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -19, snake_abs_conv Rs -24, snake_viper_wild Rs -74, snake_anaconda Rs -185, snake_viper_tick Rs -203, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -567

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.