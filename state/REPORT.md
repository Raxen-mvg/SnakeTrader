# Paper trading report

Updated 2026-11-30 13:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,094 | +13.05% | 0 | - | 237 |
| unified | 225,572 | +12.79% | 0 | - | 236 |
| intramonth | 212,767 | +6.38% | 0 | - | 235 |
| oracle | 212,164 | +6.08% | 0 | - | 233 |
| random_hold | 210,764 | +5.38% | 14 | 71% | 1,093 |
| intraweek | 207,363 | +3.68% | 45 | 51% | 4,937 |
| nifty_calls | 205,482 | +2.74% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,241 | +2.62% | 2 | 50% | 345 |
| snake_abs_exit | 204,406 | +2.20% | 2 | 50% | 345 |
| benchmark_smallcap | 203,273 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,150 | -0.42% | 1 | 100% | 255 |
| snake_abs_conv | 198,964 | -0.52% | 1 | 100% | 255 |
| snake_viper_wild | 195,087 | -2.46% | 17 | 47% | 2,973 |
| snake_anaconda | 191,714 | -4.14% | 3 | 33% | 374 |
| snake_viper_tick | 190,468 | -4.77% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,167 | -15.42% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,467 (-5.27%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,646 | +1.81% |
| benchmark | +2,655 | +1.19% |
| snake_viper_wild | +2,232 | +1.16% |
| unified | +2,107 | +0.94% |
| benchmark_smallcap | +1,827 | +0.91% |
| intramonth | +1,606 | +0.76% |
| snake_viper_tick | +891 | +0.47% |
| oracle | +564 | +0.27% |
| snake_abs_exit | +113 | +0.06% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -533 | -0.26% |
| snake_abs_conv | -549 | -0.28% |
| snake_abs | -554 | -0.28% |
| random_hold | -602 | -0.28% |
| snake_abs_exit_conv | -1,294 | -0.63% |
| snake_anaconda | -1,310 | -0.68% |
| gold | -1,463 | -0.86% |

Average per day so far: benchmark Rs +607, unified Rs +595, intramonth Rs +297, oracle Rs +283, random_hold Rs +250, intraweek Rs +171, snake_abs_exit_conv Rs +131, nifty_calls Rs +127, snake_abs_exit Rs +110, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -21, snake_abs_conv Rs -26, snake_viper_wild Rs -140, snake_anaconda Rs -218, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.