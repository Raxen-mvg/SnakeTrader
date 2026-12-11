# Paper trading report

Updated 2026-12-11 15:25 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,599 | +13.30% | 0 | - | 237 |
| unified | 222,120 | +11.06% | 0 | - | 236 |
| oracle | 215,356 | +7.68% | 1 | 0% | 279 |
| random_hold | 212,899 | +6.45% | 16 | 69% | 1,247 |
| intramonth | 212,235 | +6.12% | 0 | - | 235 |
| snake_abs_exit | 210,321 | +5.16% | 2 | 50% | 345 |
| intraweek | 207,914 | +3.96% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,076 | +3.04% | 3 | 67% | 414 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,780 | -1.11% | 1 | 100% | 255 |
| snake_abs_conv | 197,622 | -1.19% | 1 | 100% | 255 |
| snake_anaconda | 192,156 | -3.92% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_wild | 188,556 | -5.72% | 19 | 42% | 3,269 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 184,184 | -7.91% | 18 | 39% | 3,056 |
| gold | 171,731 | -14.13% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,488 (-5.76%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,591 | +0.71% |
| intraweek | +1,181 | +0.57% |
| random_hold | +347 | +0.16% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -482 | -0.24% |
| snake_viper_wild | -486 | -0.26% |
| snake_viper_tick | -514 | -0.28% |
| snake_abs_exit | -996 | -0.47% |
| snake_anaconda | -1,579 | -0.81% |
| oracle | -1,642 | -0.76% |
| gold | -1,644 | -0.95% |
| snake_abs_exit_conv | -2,048 | -0.98% |
| snake_abs_conv | -2,660 | -1.33% |
| snake_abs | -2,660 | -1.33% |
| unified | -3,827 | -1.69% |
| intramonth | -4,279 | -1.98% |

Average per day so far: benchmark Rs +512, unified Rs +425, oracle Rs +295, random_hold Rs +248, intramonth Rs +235, snake_abs_exit Rs +211, intraweek Rs +152, snake_abs_exit_conv Rs +124, benchmark_smallcap Rs +86, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -44, snake_abs_conv Rs -49, snake_anaconda Rs -167, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_wild Rs -260, snake_viper_tick Rs -386, gold Rs -544

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.