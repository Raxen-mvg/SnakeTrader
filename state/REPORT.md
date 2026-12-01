# Paper trading report

Updated 2026-12-01 11:00 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,454 | +13.23% | 0 | - | 236 |
| benchmark | 225,994 | +13.00% | 0 | - | 237 |
| intramonth | 213,678 | +6.84% | 0 | - | 235 |
| oracle | 212,680 | +6.34% | 0 | - | 233 |
| random_hold | 211,039 | +5.52% | 15 | 73% | 1,219 |
| intraweek | 208,026 | +4.01% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,147 | +3.57% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,066 | +3.53% | 3 | 67% | 385 |
| benchmark_smallcap | 204,719 | +2.36% | 0 | - | 237 |
| nifty_calls | 202,063 | +1.03% | 3 | 33% | 231 |
| snake_abs | 200,815 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,625 | +0.31% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,725 | -0.64% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,053 | -2.97% | 16 | 44% | 2,768 |
| snake_anaconda | 192,580 | -3.71% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,013 | -16.49% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,585 (-5.21%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,148 | +1.54% |
| snake_viper_wild | +3,095 | +1.58% |
| snake_viper_tick | +3,061 | +1.60% |
| snake_abs | +1,967 | +0.99% |
| snake_abs_conv | +1,963 | +0.99% |
| snake_abs_exit_conv | +1,883 | +0.92% |
| benchmark_smallcap | +1,581 | +0.78% |
| snake_anaconda | +1,170 | +0.61% |
| random_hold | +500 | +0.24% |
| unified | +288 | +0.13% |
| intraweek | +283 | +0.14% |
| intramonth | +278 | +0.13% |
| oracle | +83 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -536 | -0.24% |
| gold | -1,381 | -0.82% |
| nifty_calls | -5,453 | -2.63% |

Average per day so far: unified Rs +601, benchmark Rs +591, intramonth Rs +311, oracle Rs +288, random_hold Rs +251, intraweek Rs +182, snake_abs_exit Rs +174, snake_abs_exit_conv Rs +172, benchmark_smallcap Rs +118, nifty_calls Rs +47, snake_abs Rs +19, snake_abs_conv Rs +15, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -35, snake_viper_tick Rs -180, snake_anaconda Rs -190, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.