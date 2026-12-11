# Paper trading report

Updated 2026-12-11 15:22 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,538 | +13.27% | 0 | - | 237 |
| unified | 222,316 | +11.16% | 0 | - | 236 |
| oracle | 215,446 | +7.72% | 1 | 0% | 279 |
| random_hold | 212,801 | +6.40% | 16 | 69% | 1,247 |
| intramonth | 212,414 | +6.21% | 0 | - | 235 |
| snake_abs_exit | 210,312 | +5.16% | 2 | 50% | 345 |
| intraweek | 207,762 | +3.88% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,363 | +3.18% | 3 | 67% | 414 |
| benchmark_smallcap | 204,013 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,032 | -0.98% | 1 | 100% | 255 |
| snake_abs_conv | 197,872 | -1.06% | 1 | 100% | 255 |
| snake_anaconda | 192,182 | -3.91% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_viper_wild | 189,337 | -5.33% | 19 | 42% | 3,269 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 184,952 | -7.52% | 18 | 39% | 3,056 |
| gold | 171,879 | -14.06% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,543 (-5.73%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,530 | +0.68% |
| intraweek | +1,029 | +0.50% |
| snake_viper_wild | +295 | +0.16% |
| snake_viper_tick | +255 | +0.14% |
| random_hold | +249 | +0.12% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -617 | -0.30% |
| snake_abs_exit | -1,005 | -0.48% |
| gold | -1,496 | -0.86% |
| oracle | -1,552 | -0.71% |
| snake_anaconda | -1,553 | -0.80% |
| snake_abs_exit_conv | -1,761 | -0.85% |
| snake_abs | -2,408 | -1.20% |
| snake_abs_conv | -2,409 | -1.20% |
| unified | -3,631 | -1.61% |
| intramonth | -4,100 | -1.89% |

Average per day so far: benchmark Rs +510, unified Rs +429, oracle Rs +297, random_hold Rs +246, intramonth Rs +239, snake_abs_exit Rs +210, intraweek Rs +149, snake_abs_exit_conv Rs +130, benchmark_smallcap Rs +84, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -39, snake_abs_conv Rs -43, snake_anaconda Rs -166, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_wild Rs -242, snake_viper_tick Rs -367, gold Rs -541

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.