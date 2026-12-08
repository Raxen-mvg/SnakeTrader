# Paper trading report

Updated 2026-12-08 14:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,651 | +14.32% | 0 | - | 236 |
| benchmark | 227,211 | +13.61% | 0 | - | 237 |
| oracle | 217,403 | +8.70% | 0 | - | 233 |
| intramonth | 217,306 | +8.65% | 0 | - | 235 |
| random_hold | 212,282 | +6.14% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,380 | +5.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,654 | +3.83% | 3 | 67% | 414 |
| intraweek | 207,027 | +3.51% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,044 | +2.52% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,649 | -0.68% | 1 | 100% | 255 |
| snake_abs_conv | 198,461 | -0.77% | 1 | 100% | 255 |
| snake_viper_wild | 195,746 | -2.13% | 19 | 42% | 3,269 |
| snake_anaconda | 192,478 | -3.76% | 3 | 33% | 374 |
| snake_viper_tick | 191,165 | -4.42% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,507 | -13.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,290 (-4.35%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,400 | +0.62% |
| snake_abs_exit | +615 | +0.29% |
| benchmark_smallcap | +527 | +0.26% |
| snake_anaconda | +229 | +0.12% |
| intramonth | +177 | +0.08% |
| oracle | +149 | +0.07% |
| unified | +44 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -352 | -0.18% |
| snake_abs | -356 | -0.18% |
| intraweek | -523 | -0.25% |
| random_hold | -631 | -0.30% |
| snake_abs_exit_conv | -741 | -0.36% |
| snake_viper_wild | -860 | -0.44% |
| snake_viper_tick | -898 | -0.47% |
| gold | -937 | -0.54% |

Average per day so far: unified Rs +585, benchmark Rs +555, oracle Rs +355, intramonth Rs +353, random_hold Rs +251, snake_abs_exit Rs +247, snake_abs_exit_conv Rs +166, intraweek Rs +143, benchmark_smallcap Rs +112, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -33, snake_viper_wild Rs -104, snake_anaconda Rs -171, nifty_calls Rs -215, snake_viper_tick Rs -233, snake_nonews Rs -236, snake Rs -253, gold Rs -541

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.