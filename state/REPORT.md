# Paper trading report

Updated 2026-12-01 09:42 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 227,142 | +13.57% | 0 | - | 237 |
| unified | 226,226 | +13.11% | 0 | - | 236 |
| intramonth | 213,375 | +6.69% | 0 | - | 235 |
| oracle | 212,762 | +6.38% | 0 | - | 233 |
| random_hold | 211,160 | +5.58% | 15 | 73% | 1,219 |
| nifty_calls | 208,316 | +4.16% | 3 | 33% | 231 |
| intraweek | 208,085 | +4.04% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,126 | +3.06% | 3 | 67% | 385 |
| snake_abs_exit | 205,750 | +2.88% | 2 | 50% | 345 |
| benchmark_smallcap | 204,708 | +2.35% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,707 | -0.15% | 1 | 100% | 255 |
| snake_abs_conv | 199,517 | -0.24% | 1 | 100% | 255 |
| snake_viper_wild | 199,052 | -0.47% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,370 | -2.81% | 16 | 44% | 2,768 |
| snake_anaconda | 192,355 | -3.82% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,980 | -16.51% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,011 (-4.99%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,421 | +1.75% |
| snake_viper_tick | +3,377 | +1.77% |
| snake_abs_exit | +1,752 | +0.86% |
| benchmark_smallcap | +1,569 | +0.77% |
| snake_anaconda | +945 | +0.49% |
| snake_abs_exit_conv | +943 | +0.46% |
| snake_abs | +859 | +0.43% |
| snake_abs_conv | +855 | +0.43% |
| nifty_calls | +800 | +0.39% |
| random_hold | +621 | +0.29% |
| benchmark | +612 | +0.27% |
| intraweek | +341 | +0.16% |
| oracle | +166 | +0.08% |
| unified | +60 | +0.03% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -24 | -0.01% |
| gold | -1,414 | -0.84% |

Average per day so far: benchmark Rs +617, unified Rs +596, intramonth Rs +304, oracle Rs +290, random_hold Rs +254, nifty_calls Rs +189, intraweek Rs +184, snake_abs_exit_conv Rs +149, snake_abs_exit Rs +140, benchmark_smallcap Rs +118, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -7, snake_abs_conv Rs -12, snake_viper_wild Rs -26, snake_viper_tick Rs -171, snake_anaconda Rs -196, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.