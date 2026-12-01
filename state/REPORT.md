# Paper trading report

Updated 2026-12-01 14:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,433 | +13.22% | 0 | - | 236 |
| benchmark | 226,277 | +13.14% | 0 | - | 237 |
| intramonth | 213,414 | +6.71% | 0 | - | 235 |
| oracle | 212,233 | +6.12% | 0 | - | 233 |
| random_hold | 211,451 | +5.72% | 15 | 73% | 1,219 |
| intraweek | 208,414 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,591 | +3.79% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,020 | +3.51% | 3 | 67% | 385 |
| benchmark_smallcap | 204,461 | +2.23% | 0 | - | 237 |
| nifty_calls | 202,576 | +1.29% | 3 | 33% | 231 |
| snake_abs | 200,828 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,625 | +0.31% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,977 | -0.01% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,263 | -2.37% | 16 | 44% | 2,768 |
| snake_anaconda | 192,463 | -3.77% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,443 | -15.78% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,569 (-5.22%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,347 | +2.22% |
| snake_viper_tick | +4,270 | +2.24% |
| snake_abs_exit | +3,592 | +1.76% |
| snake_abs | +1,980 | +1.00% |
| snake_abs_conv | +1,962 | +0.99% |
| snake_abs_exit_conv | +1,838 | +0.90% |
| benchmark_smallcap | +1,323 | +0.65% |
| snake_anaconda | +1,053 | +0.55% |
| random_hold | +912 | +0.43% |
| intraweek | +671 | +0.32% |
| unified | +267 | +0.12% |
| gold | +49 | +0.03% |
| intramonth | +14 | +0.01% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -252 | -0.11% |
| oracle | -364 | -0.17% |
| nifty_calls | -4,940 | -2.38% |

Average per day so far: unified Rs +601, benchmark Rs +597, intramonth Rs +305, oracle Rs +278, random_hold Rs +260, intraweek Rs +191, snake_abs_exit Rs +185, snake_abs_exit_conv Rs +171, benchmark_smallcap Rs +112, nifty_calls Rs +59, snake_abs Rs +20, snake_abs_conv Rs +15, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -193, snake_nonews Rs -264, snake Rs -282, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.