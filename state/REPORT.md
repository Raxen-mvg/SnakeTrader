# Paper trading report

Updated 2026-12-09 13:55 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,396 | +14.20% | 0 | - | 236 |
| benchmark | 225,941 | +12.97% | 0 | - | 237 |
| intramonth | 217,243 | +8.62% | 0 | - | 235 |
| oracle | 215,928 | +7.96% | 1 | 0% | 279 |
| random_hold | 212,925 | +6.46% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,160 | +4.58% | 2 | 50% | 345 |
| intraweek | 208,238 | +4.12% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 205,950 | +2.98% | 3 | 67% | 414 |
| benchmark_smallcap | 205,604 | +2.80% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 196,875 | -1.56% | 1 | 100% | 255 |
| snake_abs_conv | 196,682 | -1.66% | 1 | 100% | 255 |
| snake_viper_wild | 195,602 | -2.20% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,055 | -4.47% | 18 | 39% | 3,056 |
| snake_anaconda | 189,790 | -5.11% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,915 | -13.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,083 (-4.46%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,102 | +0.53% |
| benchmark_smallcap | +717 | +0.35% |
| random_hold | +363 | +0.17% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -293 | -0.14% |
| unified | -404 | -0.18% |
| snake_viper_tick | -623 | -0.33% |
| snake_viper_wild | -658 | -0.34% |
| gold | -773 | -0.45% |
| benchmark | -780 | -0.34% |
| oracle | -1,566 | -0.72% |
| snake_abs | -1,685 | -0.85% |
| snake_abs_conv | -1,687 | -0.85% |
| snake_abs_exit_conv | -1,702 | -0.82% |
| snake_abs_exit | -1,870 | -0.89% |
| snake_anaconda | -2,493 | -1.30% |

Average per day so far: unified Rs +568, benchmark Rs +519, intramonth Rs +345, oracle Rs +319, random_hold Rs +259, snake_abs_exit Rs +195, intraweek Rs +165, snake_abs_exit_conv Rs +127, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -65, snake_abs_conv Rs -71, snake_viper_wild Rs -105, nifty_calls Rs -211, snake_anaconda Rs -227, snake_viper_tick Rs -229, snake_nonews Rs -231, snake Rs -248, gold Rs -542

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.