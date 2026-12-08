# Paper trading report

Updated 2026-12-08 15:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 229,336 | +14.67% | 0 | - | 236 |
| benchmark | 226,805 | +13.40% | 0 | - | 237 |
| intramonth | 218,053 | +9.03% | 0 | - | 235 |
| oracle | 217,624 | +8.81% | 1 | 0% | 279 |
| random_hold | 212,475 | +6.24% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,210 | +5.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,493 | +3.75% | 3 | 67% | 414 |
| intraweek | 206,780 | +3.39% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,921 | +2.46% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,608 | -0.70% | 1 | 100% | 255 |
| snake_abs_conv | 198,416 | -0.79% | 1 | 100% | 255 |
| snake_viper_wild | 195,378 | -2.31% | 19 | 42% | 3,269 |
| snake_anaconda | 192,310 | -3.85% | 3 | 33% | 374 |
| snake_viper_tick | 190,806 | -4.60% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,836 | -13.08% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,640 (-4.18%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +994 | +0.44% |
| intramonth | +924 | +0.42% |
| unified | +729 | +0.32% |
| snake_abs_exit | +444 | +0.21% |
| benchmark_smallcap | +404 | +0.20% |
| oracle | +370 | +0.17% |
| snake_anaconda | +62 | +0.03% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs | -397 | -0.20% |
| snake_abs_conv | -397 | -0.20% |
| random_hold | -439 | -0.21% |
| gold | -608 | -0.35% |
| intraweek | -770 | -0.37% |
| snake_abs_exit_conv | -902 | -0.43% |
| snake_viper_wild | -1,229 | -0.62% |
| snake_viper_tick | -1,257 | -0.65% |

Average per day so far: unified Rs +599, benchmark Rs +547, intramonth Rs +368, oracle Rs +360, random_hold Rs +255, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +163, intraweek Rs +138, benchmark_smallcap Rs +109, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -34, snake_viper_wild Rs -113, snake_anaconda Rs -175, nifty_calls Rs -215, snake_nonews Rs -236, snake_viper_tick Rs -242, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.