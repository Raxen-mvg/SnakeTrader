# Paper trading report

Updated 2026-12-09 14:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,571 | +14.29% | 0 | - | 236 |
| benchmark | 226,530 | +13.27% | 0 | - | 237 |
| intramonth | 217,564 | +8.78% | 0 | - | 235 |
| oracle | 216,863 | +8.43% | 1 | 0% | 279 |
| random_hold | 212,916 | +6.46% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,119 | +5.56% | 2 | 50% | 345 |
| intraweek | 208,517 | +4.26% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,625 | +3.81% | 3 | 67% | 414 |
| benchmark_smallcap | 205,974 | +2.99% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,533 | -0.23% | 1 | 100% | 255 |
| snake_abs_conv | 199,360 | -0.32% | 1 | 100% | 255 |
| snake_viper_wild | 194,947 | -2.53% | 19 | 42% | 3,269 |
| snake_anaconda | 192,069 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 190,409 | -4.80% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,754 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,439 (-4.28%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,381 | +0.67% |
| benchmark_smallcap | +1,087 | +0.53% |
| snake_abs_conv | +992 | +0.50% |
| snake_abs | +973 | +0.49% |
| random_hold | +354 | +0.17% |
| snake_abs_exit | +89 | +0.04% |
| gold | +66 | +0.04% |
| intramonth | +28 | +0.01% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_exit_conv | -26 | -0.01% |
| benchmark | -191 | -0.08% |
| snake_anaconda | -214 | -0.11% |
| unified | -229 | -0.10% |
| oracle | -631 | -0.29% |
| snake_viper_tick | -1,269 | -0.66% |
| snake_viper_wild | -1,313 | -0.67% |

Average per day so far: unified Rs +571, benchmark Rs +531, intramonth Rs +351, oracle Rs +337, random_hold Rs +258, snake_abs_exit Rs +237, intraweek Rs +170, snake_abs_exit_conv Rs +162, benchmark_smallcap Rs +130, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -10, snake_abs_conv Rs -14, snake_viper_wild Rs -120, snake_anaconda Rs -176, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -246, snake Rs -248, gold Rs -525

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.