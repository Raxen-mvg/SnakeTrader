# Paper trading report

Updated 2026-12-01 13:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,309 | +13.15% | 0 | - | 236 |
| benchmark | 226,216 | +13.11% | 0 | - | 237 |
| intramonth | 213,262 | +6.63% | 0 | - | 235 |
| oracle | 212,067 | +6.03% | 0 | - | 233 |
| random_hold | 211,390 | +5.70% | 15 | 73% | 1,219 |
| intraweek | 208,893 | +4.45% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,382 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,004 | +3.50% | 3 | 67% | 385 |
| benchmark_smallcap | 204,573 | +2.29% | 0 | - | 237 |
| nifty_calls | 202,231 | +1.11% | 3 | 33% | 231 |
| snake_abs | 200,573 | +0.29% | 1 | 100% | 255 |
| snake_abs_conv | 200,381 | +0.19% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,437 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,774 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,342 | -3.83% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,131 | -15.93% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,495 (-5.25%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,383 | +1.66% |
| snake_viper_wild | +2,807 | +1.44% |
| snake_viper_tick | +2,782 | +1.46% |
| snake_abs_exit_conv | +1,821 | +0.89% |
| snake_abs | +1,725 | +0.87% |
| snake_abs_conv | +1,719 | +0.86% |
| benchmark_smallcap | +1,435 | +0.71% |
| intraweek | +1,150 | +0.55% |
| snake_anaconda | +932 | +0.49% |
| random_hold | +851 | +0.40% |
| unified | +143 | +0.06% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -138 | -0.07% |
| gold | -263 | -0.16% |
| benchmark | -314 | -0.14% |
| oracle | -530 | -0.25% |
| nifty_calls | -5,286 | -2.55% |

Average per day so far: unified Rs +598, benchmark Rs +596, intramonth Rs +301, oracle Rs +274, random_hold Rs +259, intraweek Rs +202, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +171, benchmark_smallcap Rs +114, nifty_calls Rs +51, snake_abs Rs +14, snake_abs_conv Rs +9, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -196, snake_nonews Rs -264, snake Rs -282, gold Rs -724

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.