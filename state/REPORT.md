# Paper trading report

Updated 2026-12-04 12:49 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,067 | +13.53% | 0 | - | 236 |
| benchmark | 224,396 | +12.20% | 0 | - | 237 |
| intramonth | 215,768 | +7.88% | 0 | - | 235 |
| snake_abs_exit | 212,661 | +6.33% | 2 | 50% | 345 |
| oracle | 212,586 | +6.29% | 0 | - | 233 |
| random_hold | 211,778 | +5.89% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,790 | +4.89% | 3 | 67% | 414 |
| intraweek | 207,995 | +4.00% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,600 | +1.30% | 0 | - | 237 |
| snake_abs | 200,840 | +0.42% | 1 | 100% | 255 |
| snake_abs_conv | 200,657 | +0.33% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,300 | -1.35% | 19 | 42% | 3,269 |
| snake_anaconda | 193,172 | -3.41% | 3 | 33% | 374 |
| snake_viper_tick | 192,701 | -3.65% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,756 | -15.62% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,358 (-5.32%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,345 | +2.09% |
| snake_abs_exit_conv | +2,354 | +1.14% |
| snake_anaconda | +1,285 | +0.67% |
| random_hold | +827 | +0.39% |
| snake_abs_conv | +686 | +0.34% |
| snake_abs | +665 | +0.33% |
| oracle | +595 | +0.28% |
| benchmark | +436 | +0.20% |
| unified | +226 | +0.10% |
| intraweek | +192 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -259 | -0.12% |
| gold | -1,628 | -0.95% |
| benchmark_smallcap | -1,704 | -0.83% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,828 | -2.44% |
| snake_viper_wild | -4,967 | -2.46% |

Average per day so far: unified Rs +576, benchmark Rs +519, intramonth Rs +335, snake_abs_exit Rs +288, oracle Rs +268, random_hold Rs +251, snake_abs_exit_conv Rs +223, intraweek Rs +170, benchmark_smallcap Rs +60, snake_abs Rs +19, snake_abs_conv Rs +15, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -69, snake_anaconda Rs -163, snake_viper_tick Rs -203, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -665

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.