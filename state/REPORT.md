# Paper trading report

Updated 2026-11-30 11:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,463 | +13.23% | 0 | - | 236 |
| benchmark | 225,474 | +12.74% | 0 | - | 237 |
| intramonth | 213,794 | +6.90% | 0 | - | 235 |
| oracle | 213,150 | +6.58% | 0 | - | 233 |
| random_hold | 210,828 | +5.41% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 207,554 | +3.78% | 2 | 50% | 345 |
| intraweek | 207,253 | +3.63% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,906 | +3.45% | 2 | 50% | 345 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| nifty_calls | 202,327 | +1.16% | 3 | 33% | 231 |
| snake_abs | 201,312 | +0.66% | 1 | 100% | 255 |
| snake_abs_conv | 201,152 | +0.58% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,780 | -1.11% | 17 | 47% | 2,973 |
| snake_anaconda | 194,434 | -2.78% | 3 | 33% | 374 |
| snake_viper_tick | 193,080 | -3.46% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,101 | -15.45% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,210 (-4.89%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,924 | +2.55% |
| snake_viper_tick | +3,502 | +1.85% |
| unified | +2,998 | +1.34% |
| intramonth | +2,633 | +1.25% |
| snake_abs_exit | +2,612 | +1.28% |
| benchmark | +2,035 | +0.91% |
| benchmark_smallcap | +1,782 | +0.89% |
| snake_abs_conv | +1,639 | +0.82% |
| snake_abs | +1,608 | +0.81% |
| oracle | +1,550 | +0.73% |
| snake_anaconda | +1,409 | +0.73% |
| snake_abs_exit_conv | +1,019 | +0.49% |
| nifty_calls | +492 | +0.24% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| random_hold | -538 | -0.26% |
| intraweek | -642 | -0.31% |
| gold | -1,529 | -0.90% |

Average per day so far: unified Rs +615, benchmark Rs +592, intramonth Rs +321, oracle Rs +306, random_hold Rs +252, snake_abs_exit_conv Rs +189, snake_abs_exit Rs +173, intraweek Rs +169, benchmark_smallcap Rs +83, nifty_calls Rs +54, snake_abs Rs +32, snake_abs_conv Rs +29, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -63, snake_anaconda Rs -146, snake_viper_tick Rs -216, snake_nonews Rs -270, snake Rs -289, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.