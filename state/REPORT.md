# Paper trading report

Updated 2026-12-11 15:07 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,469 | +13.23% | 0 | - | 237 |
| unified | 223,446 | +11.72% | 0 | - | 236 |
| oracle | 215,839 | +7.92% | 1 | 0% | 279 |
| intramonth | 213,334 | +6.67% | 0 | - | 235 |
| random_hold | 212,757 | +6.38% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,318 | +5.16% | 2 | 50% | 345 |
| intraweek | 207,802 | +3.90% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,545 | +3.27% | 3 | 67% | 414 |
| benchmark_smallcap | 204,001 | +2.00% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,157 | -0.92% | 1 | 100% | 255 |
| snake_abs_conv | 197,994 | -1.00% | 1 | 100% | 255 |
| snake_anaconda | 192,060 | -3.97% | 3 | 33% | 374 |
| snake_viper_wild | 189,898 | -5.05% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,503 | -7.25% | 18 | 39% | 3,056 |
| gold | 171,238 | -14.38% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,012 (-5.49%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,461 | +0.65% |
| intraweek | +1,069 | +0.52% |
| snake_viper_wild | +856 | +0.45% |
| snake_viper_tick | +805 | +0.44% |
| random_hold | +206 | +0.10% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -628 | -0.31% |
| snake_abs_exit | -999 | -0.47% |
| oracle | -1,159 | -0.53% |
| snake_abs_exit_conv | -1,579 | -0.76% |
| snake_anaconda | -1,676 | -0.86% |
| gold | -2,137 | -1.23% |
| snake_abs | -2,283 | -1.14% |
| snake_abs_conv | -2,288 | -1.14% |
| unified | -2,501 | -1.11% |
| intramonth | -3,180 | -1.47% |

Average per day so far: benchmark Rs +509, unified Rs +451, oracle Rs +305, intramonth Rs +256, random_hold Rs +245, snake_abs_exit Rs +211, intraweek Rs +150, snake_abs_exit_conv Rs +134, benchmark_smallcap Rs +83, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -37, snake_abs_conv Rs -41, snake_anaconda Rs -169, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -230, snake Rs -238, snake_viper_tick Rs -354, gold Rs -553

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.