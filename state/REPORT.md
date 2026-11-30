# Paper trading report

Updated 2026-11-30 09:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,332 | +13.17% | 0 | - | 236 |
| benchmark | 225,428 | +12.71% | 0 | - | 237 |
| oracle | 213,917 | +6.96% | 0 | - | 233 |
| intramonth | 213,547 | +6.77% | 0 | - | 235 |
| random_hold | 211,320 | +5.66% | 14 | 71% | 1,093 |
| intraweek | 207,989 | +3.99% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,251 | +3.62% | 2 | 50% | 345 |
| snake_abs_exit | 206,402 | +3.20% | 2 | 50% | 345 |
| benchmark_smallcap | 203,811 | +1.91% | 0 | - | 237 |
| nifty_calls | 202,425 | +1.21% | 3 | 33% | 231 |
| snake_abs | 201,289 | +0.64% | 1 | 100% | 255 |
| snake_abs_conv | 201,104 | +0.55% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,027 | -1.49% | 16 | 50% | 2,827 |
| snake_anaconda | 194,631 | -2.68% | 3 | 33% | 374 |
| snake_viper_tick | 193,358 | -3.32% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,874 | -15.06% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,441 (-4.78%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,172 | +2.16% |
| snake_viper_tick | +3,781 | +1.99% |
| unified | +2,867 | +1.28% |
| intramonth | +2,386 | +1.13% |
| benchmark_smallcap | +2,365 | +1.17% |
| oracle | +2,317 | +1.09% |
| snake_abs_exit | +2,109 | +1.03% |
| benchmark | +1,989 | +0.89% |
| snake_anaconda | +1,607 | +0.83% |
| snake_abs_conv | +1,591 | +0.80% |
| snake_abs | +1,585 | +0.79% |
| snake_abs_exit_conv | +716 | +0.35% |
| nifty_calls | +589 | +0.29% |
| intraweek | +93 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| random_hold | -46 | -0.02% |
| gold | -756 | -0.44% |

Average per day so far: unified Rs +612, benchmark Rs +591, oracle Rs +324, intramonth Rs +315, random_hold Rs +263, intraweek Rs +186, snake_abs_exit_conv Rs +181, snake_abs_exit Rs +160, benchmark_smallcap Rs +98, nifty_calls Rs +56, snake_abs Rs +31, snake_abs_conv Rs +28, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -85, snake_anaconda Rs -141, snake_viper_tick Rs -208, snake_nonews Rs -270, snake Rs -289, gold Rs -701

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.