# Paper trading report

Updated 2026-12-01 11:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,887 | +12.94% | 0 | - | 237 |
| unified | 225,837 | +12.92% | 0 | - | 236 |
| intramonth | 212,770 | +6.38% | 0 | - | 235 |
| oracle | 212,738 | +6.37% | 0 | - | 233 |
| random_hold | 211,348 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,431 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,277 | +3.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,813 | +3.41% | 3 | 67% | 385 |
| benchmark_smallcap | 204,439 | +2.22% | 0 | - | 237 |
| nifty_calls | 201,582 | +0.79% | 3 | 33% | 231 |
| snake_abs | 200,277 | +0.14% | 1 | 100% | 255 |
| snake_abs_conv | 200,081 | +0.04% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,601 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,899 | -2.55% | 16 | 44% | 2,768 |
| snake_anaconda | 192,198 | -3.90% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,915 | -16.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,343 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,971 | +2.03% |
| snake_viper_tick | +3,906 | +2.04% |
| snake_abs_exit | +3,278 | +1.61% |
| snake_abs_exit_conv | +1,630 | +0.79% |
| snake_abs | +1,429 | +0.72% |
| snake_abs_conv | +1,418 | +0.71% |
| benchmark_smallcap | +1,300 | +0.64% |
| random_hold | +809 | +0.38% |
| snake_anaconda | +787 | +0.41% |
| intraweek | +687 | +0.33% |
| oracle | +141 | +0.07% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -329 | -0.14% |
| intramonth | -629 | -0.29% |
| benchmark | -643 | -0.28% |
| gold | -1,480 | -0.88% |
| nifty_calls | -5,935 | -2.86% |

Average per day so far: benchmark Rs +588, unified Rs +587, intramonth Rs +290, oracle Rs +290, random_hold Rs +258, intraweek Rs +192, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +111, nifty_calls Rs +36, snake_abs Rs +7, snake_abs_conv Rs +2, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -752

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.