# Paper trading report

Updated 2026-12-09 14:31 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,488 | +14.24% | 0 | - | 236 |
| benchmark | 226,362 | +13.18% | 0 | - | 237 |
| intramonth | 217,428 | +8.71% | 0 | - | 235 |
| oracle | 216,657 | +8.33% | 1 | 0% | 279 |
| random_hold | 212,978 | +6.49% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,948 | +5.47% | 2 | 50% | 345 |
| intraweek | 208,397 | +4.20% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,571 | +3.79% | 3 | 67% | 414 |
| benchmark_smallcap | 205,986 | +2.99% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,530 | -0.73% | 1 | 100% | 255 |
| snake_abs_conv | 198,368 | -0.82% | 1 | 100% | 255 |
| snake_viper_wild | 195,245 | -2.38% | 19 | 42% | 3,269 |
| snake_anaconda | 191,835 | -4.08% | 3 | 33% | 374 |
| snake_viper_tick | 190,702 | -4.65% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,326 | -13.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,369 (-4.32%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,261 | +0.61% |
| benchmark_smallcap | +1,099 | +0.54% |
| random_hold | +416 | +0.20% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_abs_conv | -1 | -0.00% |
| snake_abs | -30 | -0.01% |
| snake_abs_exit_conv | -81 | -0.04% |
| snake_abs_exit | -82 | -0.04% |
| intramonth | -108 | -0.05% |
| unified | -312 | -0.14% |
| benchmark | -360 | -0.16% |
| gold | -362 | -0.21% |
| snake_anaconda | -448 | -0.23% |
| oracle | -837 | -0.39% |
| snake_viper_tick | -976 | -0.51% |
| snake_viper_wild | -1,015 | -0.52% |

Average per day so far: unified Rs +570, benchmark Rs +527, intramonth Rs +349, oracle Rs +333, random_hold Rs +260, snake_abs_exit Rs +233, intraweek Rs +168, snake_abs_exit_conv Rs +161, benchmark_smallcap Rs +130, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -31, snake_abs_conv Rs -35, snake_viper_wild Rs -113, snake_anaconda Rs -181, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -238, snake Rs -248, gold Rs -533

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.