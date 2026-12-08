# Paper trading report

Updated 2026-12-08 13:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,910 | +14.46% | 0 | - | 236 |
| benchmark | 227,234 | +13.62% | 0 | - | 237 |
| oracle | 217,690 | +8.85% | 0 | - | 233 |
| intramonth | 217,601 | +8.80% | 0 | - | 235 |
| random_hold | 212,393 | +6.20% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,589 | +5.29% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,219 | +3.61% | 3 | 67% | 414 |
| intraweek | 207,029 | +3.52% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,380 | +2.69% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,958 | -1.02% | 1 | 100% | 255 |
| snake_viper_wild | 197,937 | -1.03% | 19 | 42% | 3,269 |
| snake_abs_conv | 197,756 | -1.12% | 1 | 100% | 255 |
| snake_viper_tick | 193,305 | -3.35% | 18 | 39% | 3,056 |
| snake_anaconda | 191,430 | -4.29% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,836 | -13.08% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,516 (-4.24%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,423 | +0.63% |
| snake_viper_wild | +1,331 | +0.68% |
| snake_viper_tick | +1,242 | +0.65% |
| benchmark_smallcap | +863 | +0.42% |
| intramonth | +472 | +0.22% |
| oracle | +436 | +0.20% |
| unified | +303 | +0.13% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -176 | -0.08% |
| random_hold | -520 | -0.24% |
| intraweek | -521 | -0.25% |
| gold | -608 | -0.35% |
| snake_anaconda | -819 | -0.43% |
| snake_abs | -1,046 | -0.53% |
| snake_abs_conv | -1,057 | -0.53% |
| snake_abs_exit_conv | -1,176 | -0.56% |

Average per day so far: unified Rs +590, benchmark Rs +556, oracle Rs +361, intramonth Rs +359, random_hold Rs +253, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +157, intraweek Rs +143, benchmark_smallcap Rs +120, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -43, snake_abs_conv Rs -49, snake_viper_wild Rs -50, snake_viper_tick Rs -176, snake_anaconda Rs -195, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.