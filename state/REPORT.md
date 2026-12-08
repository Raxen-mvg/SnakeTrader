# Paper trading report

Updated 2026-12-08 14:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,811 | +14.41% | 0 | - | 236 |
| benchmark | 227,150 | +13.57% | 0 | - | 237 |
| oracle | 217,657 | +8.83% | 0 | - | 233 |
| intramonth | 217,466 | +8.73% | 0 | - | 235 |
| random_hold | 212,451 | +6.22% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,240 | +5.62% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,817 | +3.91% | 3 | 67% | 414 |
| intraweek | 206,953 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,664 | -0.67% | 1 | 100% | 255 |
| snake_abs_conv | 198,472 | -0.76% | 1 | 100% | 255 |
| snake_viper_wild | 197,030 | -1.49% | 19 | 42% | 3,269 |
| snake_anaconda | 192,436 | -3.78% | 3 | 33% | 374 |
| snake_viper_tick | 192,425 | -3.79% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,836 | -13.08% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,459 (-4.27%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,339 | +0.59% |
| benchmark_smallcap | +751 | +0.37% |
| snake_abs_exit | +474 | +0.23% |
| snake_viper_wild | +424 | +0.22% |
| oracle | +403 | +0.18% |
| snake_viper_tick | +362 | +0.19% |
| intramonth | +336 | +0.15% |
| unified | +204 | +0.09% |
| snake_anaconda | +187 | +0.10% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -341 | -0.17% |
| snake_abs_conv | -341 | -0.17% |
| random_hold | -462 | -0.22% |
| snake_abs_exit_conv | -578 | -0.28% |
| intraweek | -597 | -0.29% |
| gold | -608 | -0.35% |

Average per day so far: unified Rs +588, benchmark Rs +554, oracle Rs +360, intramonth Rs +356, random_hold Rs +254, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +170, intraweek Rs +142, benchmark_smallcap Rs +117, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -72, snake_anaconda Rs -172, snake_viper_tick Rs -199, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.