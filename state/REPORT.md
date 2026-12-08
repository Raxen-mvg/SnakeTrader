# Paper trading report

Updated 2026-12-08 14:16 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,895 | +14.45% | 0 | - | 236 |
| benchmark | 227,226 | +13.61% | 0 | - | 237 |
| oracle | 217,710 | +8.86% | 0 | - | 233 |
| intramonth | 217,515 | +8.76% | 0 | - | 235 |
| random_hold | 212,516 | +6.26% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,238 | +5.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,815 | +3.91% | 3 | 67% | 414 |
| intraweek | 207,103 | +3.55% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,313 | +2.66% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,606 | -0.70% | 1 | 100% | 255 |
| snake_abs_conv | 198,417 | -0.79% | 1 | 100% | 255 |
| snake_viper_wild | 197,080 | -1.46% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,473 | -3.76% | 18 | 39% | 3,056 |
| snake_anaconda | 192,443 | -3.78% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,589 | -13.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,513 (-4.24%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,415 | +0.63% |
| benchmark_smallcap | +796 | +0.39% |
| snake_viper_wild | +473 | +0.24% |
| snake_abs_exit | +472 | +0.22% |
| oracle | +456 | +0.21% |
| snake_viper_tick | +410 | +0.21% |
| intramonth | +385 | +0.18% |
| unified | +288 | +0.13% |
| snake_anaconda | +194 | +0.10% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_conv | -396 | -0.20% |
| random_hold | -397 | -0.19% |
| snake_abs | -399 | -0.20% |
| intraweek | -448 | -0.22% |
| snake_abs_exit_conv | -580 | -0.28% |
| gold | -855 | -0.49% |

Average per day so far: unified Rs +590, benchmark Rs +556, oracle Rs +361, intramonth Rs +357, random_hold Rs +255, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +170, intraweek Rs +145, benchmark_smallcap Rs +118, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -34, snake_viper_wild Rs -71, snake_anaconda Rs -172, snake_viper_tick Rs -198, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -539

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.