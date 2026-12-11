# Paper trading report

Updated 2026-12-11 14:07 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,660 | +13.33% | 0 | - | 237 |
| unified | 222,849 | +11.43% | 0 | - | 236 |
| oracle | 216,282 | +8.14% | 1 | 0% | 279 |
| intramonth | 213,271 | +6.64% | 0 | - | 235 |
| random_hold | 212,843 | +6.42% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,061 | +5.53% | 2 | 50% | 345 |
| intraweek | 207,941 | +3.97% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,170 | +3.58% | 3 | 67% | 414 |
| benchmark_smallcap | 204,080 | +2.04% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,434 | -0.28% | 1 | 100% | 255 |
| snake_abs_conv | 199,254 | -0.37% | 1 | 100% | 255 |
| snake_anaconda | 192,877 | -3.56% | 3 | 33% | 374 |
| snake_viper_wild | 189,921 | -5.04% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,520 | -7.24% | 18 | 39% | 3,056 |
| gold | 170,844 | -14.58% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,979 (-5.51%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,652 | +0.73% |
| intraweek | +1,208 | +0.58% |
| snake_viper_wild | +879 | +0.47% |
| snake_viper_tick | +822 | +0.45% |
| random_hold | +291 | +0.14% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -256 | -0.12% |
| benchmark_smallcap | -549 | -0.27% |
| oracle | -716 | -0.33% |
| snake_anaconda | -859 | -0.44% |
| snake_abs_exit_conv | -954 | -0.46% |
| snake_abs | -1,006 | -0.50% |
| snake_abs_conv | -1,028 | -0.51% |
| gold | -2,532 | -1.46% |
| unified | -3,098 | -1.37% |
| intramonth | -3,243 | -1.50% |

Average per day so far: benchmark Rs +513, unified Rs +439, oracle Rs +313, intramonth Rs +255, random_hold Rs +247, snake_abs_exit Rs +226, intraweek Rs +153, snake_abs_exit_conv Rs +146, benchmark_smallcap Rs +85, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -11, snake_abs_conv Rs -15, snake_anaconda Rs -152, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -229, snake Rs -238, snake_viper_tick Rs -353, gold Rs -561

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.