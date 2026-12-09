# Paper trading report

Updated 2026-12-09 12:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,544 | +14.27% | 0 | - | 236 |
| benchmark | 226,461 | +13.23% | 0 | - | 237 |
| intramonth | 217,549 | +8.77% | 0 | - | 235 |
| oracle | 216,096 | +8.05% | 1 | 0% | 279 |
| random_hold | 213,013 | +6.51% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,851 | +5.42% | 2 | 50% | 345 |
| intraweek | 208,263 | +4.13% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,351 | +3.67% | 3 | 67% | 414 |
| benchmark_smallcap | 205,986 | +2.99% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,351 | -0.82% | 1 | 100% | 255 |
| snake_abs_conv | 198,160 | -0.92% | 1 | 100% | 255 |
| snake_viper_wild | 194,934 | -2.53% | 19 | 42% | 3,269 |
| snake_anaconda | 191,366 | -4.32% | 3 | 33% | 374 |
| snake_viper_tick | 190,393 | -4.80% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,586 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,309 (-4.35%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,126 | +0.54% |
| benchmark_smallcap | +1,099 | +0.54% |
| random_hold | +451 | +0.21% |
| intramonth | +12 | +0.01% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_exit | -179 | -0.09% |
| snake_abs_conv | -208 | -0.10% |
| snake_abs | -209 | -0.10% |
| unified | -256 | -0.11% |
| benchmark | -260 | -0.12% |
| snake_abs_exit_conv | -301 | -0.14% |
| snake_anaconda | -917 | -0.48% |
| gold | -1,101 | -0.63% |
| snake_viper_tick | -1,284 | -0.67% |
| snake_viper_wild | -1,326 | -0.68% |
| oracle | -1,398 | -0.64% |

Average per day so far: unified Rs +571, benchmark Rs +529, intramonth Rs +351, oracle Rs +322, random_hold Rs +260, snake_abs_exit Rs +231, intraweek Rs +165, snake_abs_exit_conv Rs +156, benchmark_smallcap Rs +130, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -34, snake_abs_conv Rs -39, snake_viper_wild Rs -121, snake_anaconda Rs -192, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -246, snake Rs -248, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.