# Paper trading report

Updated 2026-12-08 14:31 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,814 | +14.41% | 0 | - | 236 |
| benchmark | 227,218 | +13.61% | 0 | - | 237 |
| oracle | 217,642 | +8.82% | 0 | - | 233 |
| intramonth | 217,465 | +8.73% | 0 | - | 235 |
| random_hold | 212,471 | +6.24% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,078 | +5.54% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,587 | +3.79% | 3 | 67% | 414 |
| intraweek | 207,053 | +3.53% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,190 | +2.60% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,346 | -0.83% | 1 | 100% | 255 |
| snake_abs_conv | 198,153 | -0.92% | 1 | 100% | 255 |
| snake_viper_wild | 197,120 | -1.44% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,508 | -3.75% | 18 | 39% | 3,056 |
| snake_anaconda | 192,193 | -3.90% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,655 | -13.17% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,451 (-4.27%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,408 | +0.62% |
| benchmark_smallcap | +673 | +0.33% |
| snake_viper_wild | +513 | +0.26% |
| snake_viper_tick | +445 | +0.23% |
| oracle | +388 | +0.18% |
| intramonth | +336 | +0.15% |
| snake_abs_exit | +312 | +0.15% |
| unified | +207 | +0.09% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_anaconda | -56 | -0.03% |
| random_hold | -442 | -0.21% |
| intraweek | -498 | -0.24% |
| snake_abs | -659 | -0.33% |
| snake_abs_conv | -660 | -0.33% |
| gold | -789 | -0.45% |
| snake_abs_exit_conv | -808 | -0.39% |

Average per day so far: unified Rs +588, benchmark Rs +555, oracle Rs +360, intramonth Rs +356, random_hold Rs +255, snake_abs_exit Rs +241, snake_abs_exit_conv Rs +165, intraweek Rs +144, benchmark_smallcap Rs +115, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -35, snake_abs_conv Rs -40, snake_viper_wild Rs -70, snake_anaconda Rs -177, snake_viper_tick Rs -197, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -538

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.