# Paper trading report

Updated 2026-12-11 13:19 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,124 | +13.06% | 0 | - | 237 |
| unified | 221,749 | +10.88% | 0 | - | 236 |
| oracle | 215,827 | +7.91% | 1 | 0% | 279 |
| intramonth | 212,858 | +6.43% | 0 | - | 235 |
| random_hold | 212,666 | +6.33% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,264 | +5.63% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,104 | +4.05% | 3 | 67% | 414 |
| intraweek | 207,531 | +3.77% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,744 | +1.87% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,424 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,249 | -0.38% | 1 | 100% | 255 |
| snake_viper_wild | 193,008 | -3.50% | 19 | 42% | 3,269 |
| snake_anaconda | 192,855 | -3.57% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,540 | -5.73% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,939 | -15.03% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,526 (-5.74%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,966 | +2.10% |
| snake_viper_tick | +3,842 | +2.08% |
| benchmark | +1,117 | +0.50% |
| intraweek | +798 | +0.39% |
| random_hold | +114 | +0.05% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -20 | -0.01% |
| snake_abs_exit | -53 | -0.03% |
| snake_anaconda | -881 | -0.46% |
| benchmark_smallcap | -886 | -0.43% |
| snake_abs | -1,016 | -0.51% |
| snake_abs_conv | -1,032 | -0.52% |
| oracle | -1,171 | -0.54% |
| gold | -3,436 | -1.98% |
| intramonth | -3,656 | -1.69% |
| unified | -4,198 | -1.86% |

Average per day so far: benchmark Rs +502, unified Rs +418, oracle Rs +304, intramonth Rs +247, random_hold Rs +244, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +165, intraweek Rs +145, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -15, snake_anaconda Rs -152, snake_viper_wild Rs -159, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -280, gold Rs -578

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.