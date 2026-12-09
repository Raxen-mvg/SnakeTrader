# Paper trading report

Updated 2026-12-09 14:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,532 | +14.27% | 0 | - | 236 |
| benchmark | 226,652 | +13.33% | 0 | - | 237 |
| intramonth | 217,498 | +8.75% | 0 | - | 235 |
| oracle | 216,838 | +8.42% | 1 | 0% | 279 |
| random_hold | 212,891 | +6.45% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,170 | +5.58% | 2 | 50% | 345 |
| intraweek | 208,488 | +4.24% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,664 | +3.83% | 3 | 67% | 414 |
| benchmark_smallcap | 205,997 | +3.00% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,559 | -0.22% | 1 | 100% | 255 |
| snake_abs_conv | 199,385 | -0.31% | 1 | 100% | 255 |
| snake_viper_wild | 194,969 | -2.52% | 19 | 42% | 3,269 |
| snake_anaconda | 192,098 | -3.95% | 3 | 33% | 374 |
| snake_viper_tick | 190,428 | -4.79% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,416 (-4.29%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,352 | +0.65% |
| benchmark_smallcap | +1,110 | +0.54% |
| snake_abs_conv | +1,017 | +0.51% |
| snake_abs | +999 | +0.50% |
| random_hold | +329 | +0.15% |
| snake_abs_exit | +140 | +0.07% |
| snake_abs_exit_conv | +12 | +0.01% |
| gold | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intramonth | -38 | -0.02% |
| benchmark | -69 | -0.03% |
| snake_anaconda | -185 | -0.10% |
| unified | -268 | -0.12% |
| oracle | -655 | -0.30% |
| snake_viper_tick | -1,249 | -0.65% |
| snake_viper_wild | -1,291 | -0.66% |

Average per day so far: unified Rs +571, benchmark Rs +533, intramonth Rs +350, oracle Rs +337, random_hold Rs +258, snake_abs_exit Rs +238, intraweek Rs +170, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +130, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_viper_wild Rs -120, snake_anaconda Rs -176, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -245, snake Rs -248, gold Rs -526

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.