# Paper trading report

Updated 2026-12-04 13:31 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,074 | +13.54% | 0 | - | 236 |
| benchmark | 224,702 | +12.35% | 0 | - | 237 |
| intramonth | 215,763 | +7.88% | 0 | - | 235 |
| snake_abs_exit | 213,834 | +6.92% | 2 | 50% | 345 |
| oracle | 212,843 | +6.42% | 0 | - | 233 |
| random_hold | 211,425 | +5.71% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 211,233 | +5.62% | 3 | 67% | 414 |
| intraweek | 207,590 | +3.79% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,925 | +1.46% | 0 | - | 237 |
| snake_abs | 202,353 | +1.18% | 1 | 100% | 255 |
| snake_abs_conv | 202,174 | +1.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,660 | -1.17% | 19 | 42% | 3,269 |
| snake_anaconda | 194,927 | -2.54% | 3 | 33% | 374 |
| snake_viper_tick | 193,066 | -3.47% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,427 | -15.79% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,449 (-5.28%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +5,518 | +2.65% |
| snake_abs_exit_conv | +3,797 | +1.83% |
| snake_anaconda | +3,040 | +1.58% |
| snake_abs_conv | +2,203 | +1.10% |
| snake_abs | +2,177 | +1.09% |
| oracle | +853 | +0.40% |
| benchmark | +742 | +0.33% |
| random_hold | +473 | +0.22% |
| unified | +233 | +0.10% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -213 | -0.10% |
| intramonth | -264 | -0.12% |
| benchmark_smallcap | -1,379 | -0.68% |
| gold | -1,956 | -1.15% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,464 | -2.26% |
| snake_viper_wild | -4,608 | -2.28% |

Average per day so far: unified Rs +576, benchmark Rs +526, intramonth Rs +335, snake_abs_exit Rs +314, oracle Rs +273, snake_abs_exit_conv Rs +255, random_hold Rs +243, intraweek Rs +161, benchmark_smallcap Rs +68, snake_abs Rs +52, snake_abs_conv Rs +49, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -60, snake_anaconda Rs -121, snake_viper_tick Rs -193, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -672

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.