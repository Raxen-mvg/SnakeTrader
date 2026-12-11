# Paper trading report

Updated 2026-12-11 14:25 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,583 | +13.29% | 0 | - | 237 |
| unified | 221,942 | +10.97% | 0 | - | 236 |
| oracle | 216,186 | +8.09% | 1 | 0% | 279 |
| random_hold | 212,823 | +6.41% | 16 | 69% | 1,247 |
| intramonth | 212,582 | +6.29% | 0 | - | 235 |
| snake_abs_exit | 211,050 | +5.53% | 2 | 50% | 345 |
| intraweek | 207,846 | +3.92% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,399 | +3.70% | 3 | 67% | 414 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,592 | -0.20% | 1 | 100% | 255 |
| snake_abs_conv | 199,411 | -0.29% | 1 | 100% | 255 |
| snake_anaconda | 192,957 | -3.52% | 3 | 33% | 374 |
| snake_viper_wild | 190,759 | -4.62% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,344 | -6.83% | 18 | 39% | 3,056 |
| gold | 170,926 | -14.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,647 (-5.68%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,718 | +0.91% |
| snake_viper_tick | +1,646 | +0.89% |
| benchmark | +1,576 | +0.70% |
| intraweek | +1,113 | +0.54% |
| random_hold | +271 | +0.13% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -267 | -0.13% |
| benchmark_smallcap | -482 | -0.24% |
| snake_abs_exit_conv | -725 | -0.35% |
| snake_anaconda | -779 | -0.40% |
| oracle | -811 | -0.37% |
| snake_abs | -848 | -0.42% |
| snake_abs_conv | -871 | -0.43% |
| gold | -2,450 | -1.41% |
| intramonth | -3,932 | -1.82% |
| unified | -4,006 | -1.77% |

Average per day so far: benchmark Rs +511, unified Rs +422, oracle Rs +311, random_hold Rs +247, intramonth Rs +242, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +151, intraweek Rs +151, benchmark_smallcap Rs +86, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -8, snake_abs_conv Rs -12, snake_anaconda Rs -150, nifty_calls Rs -203, snake_viper_wild Rs -210, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -333, gold Rs -559

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.