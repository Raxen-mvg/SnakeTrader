# Paper trading report

Updated 2026-11-30 13:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,964 | +12.98% | 0 | - | 237 |
| unified | 225,184 | +12.59% | 0 | - | 236 |
| oracle | 212,469 | +6.24% | 0 | - | 233 |
| intramonth | 212,458 | +6.23% | 0 | - | 235 |
| random_hold | 210,684 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,227 | +3.61% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,428 | +2.71% | 2 | 50% | 345 |
| nifty_calls | 205,001 | +2.50% | 3 | 33% | 231 |
| snake_abs_exit | 204,348 | +2.17% | 2 | 50% | 345 |
| benchmark_smallcap | 203,250 | +1.62% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,899 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,718 | -0.64% | 1 | 100% | 255 |
| snake_viper_wild | 196,595 | -1.70% | 17 | 47% | 2,973 |
| snake_anaconda | 191,996 | -4.00% | 3 | 33% | 374 |
| snake_viper_tick | 191,924 | -4.04% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,265 | -15.37% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,394 (-5.30%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,740 | +1.94% |
| nifty_calls | +3,165 | +1.57% |
| benchmark | +2,524 | +1.13% |
| snake_viper_tick | +2,346 | +1.24% |
| benchmark_smallcap | +1,805 | +0.90% |
| unified | +1,719 | +0.77% |
| intramonth | +1,296 | +0.61% |
| oracle | +869 | +0.41% |
| snake_abs_exit | +54 | +0.03% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -669 | -0.32% |
| random_hold | -681 | -0.32% |
| snake_abs_conv | -795 | -0.40% |
| snake_abs | -805 | -0.40% |
| snake_anaconda | -1,028 | -0.53% |
| snake_abs_exit_conv | -1,107 | -0.54% |
| gold | -1,365 | -0.80% |

Average per day so far: benchmark Rs +604, unified Rs +586, oracle Rs +290, intramonth Rs +290, random_hold Rs +248, intraweek Rs +168, snake_abs_exit_conv Rs +136, nifty_calls Rs +116, snake_abs_exit Rs +109, benchmark_smallcap Rs +83, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -27, snake_abs_conv Rs -32, snake_viper_wild Rs -97, snake_anaconda Rs -211, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -715

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.