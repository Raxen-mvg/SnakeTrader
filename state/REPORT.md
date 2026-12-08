# Paper trading report

Updated 2026-12-08 13:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,994 | +14.50% | 0 | - | 236 |
| benchmark | 227,264 | +13.63% | 0 | - | 237 |
| intramonth | 217,669 | +8.84% | 0 | - | 235 |
| oracle | 217,611 | +8.80% | 0 | - | 233 |
| random_hold | 212,352 | +6.18% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,400 | +5.70% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,121 | +4.06% | 3 | 67% | 414 |
| intraweek | 206,960 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,380 | +2.69% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,903 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,708 | -0.65% | 1 | 100% | 255 |
| snake_viper_wild | 197,855 | -1.07% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,229 | -3.38% | 18 | 39% | 3,056 |
| snake_anaconda | 192,380 | -3.81% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,918 | -13.04% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,524 (-4.24%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,454 | +0.64% |
| snake_viper_wild | +1,248 | +0.64% |
| snake_viper_tick | +1,167 | +0.61% |
| benchmark_smallcap | +863 | +0.42% |
| snake_abs_exit | +634 | +0.30% |
| intramonth | +540 | +0.25% |
| unified | +387 | +0.17% |
| oracle | +357 | +0.16% |
| snake_anaconda | +131 | +0.07% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -101 | -0.05% |
| snake_abs_conv | -105 | -0.05% |
| snake_abs_exit_conv | -274 | -0.13% |
| gold | -526 | -0.30% |
| random_hold | -561 | -0.26% |
| intraweek | -591 | -0.28% |

Average per day so far: unified Rs +592, benchmark Rs +556, intramonth Rs +361, oracle Rs +359, random_hold Rs +252, snake_abs_exit Rs +248, snake_abs_exit_conv Rs +177, intraweek Rs +142, benchmark_smallcap Rs +120, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -28, snake_viper_wild Rs -52, snake_anaconda Rs -173, snake_viper_tick Rs -178, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.