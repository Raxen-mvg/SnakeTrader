# Paper trading report

Updated 2026-12-08 14:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,770 | +14.38% | 0 | - | 236 |
| benchmark | 227,073 | +13.54% | 0 | - | 237 |
| oracle | 217,483 | +8.74% | 0 | - | 233 |
| intramonth | 217,449 | +8.72% | 0 | - | 235 |
| random_hold | 212,503 | +6.25% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,397 | +5.70% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,919 | +3.96% | 3 | 67% | 414 |
| intraweek | 207,132 | +3.57% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,089 | +2.54% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,680 | -0.66% | 1 | 100% | 255 |
| snake_abs_conv | 198,492 | -0.75% | 1 | 100% | 255 |
| snake_viper_wild | 197,268 | -1.37% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,652 | -3.67% | 18 | 39% | 3,056 |
| snake_anaconda | 192,507 | -3.75% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,622 | -13.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,399 (-4.30%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,262 | +0.56% |
| snake_viper_wild | +662 | +0.34% |
| snake_abs_exit | +632 | +0.30% |
| snake_viper_tick | +589 | +0.31% |
| benchmark_smallcap | +572 | +0.28% |
| intramonth | +319 | +0.15% |
| snake_anaconda | +258 | +0.13% |
| oracle | +229 | +0.10% |
| unified | +163 | +0.07% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_conv | -321 | -0.16% |
| snake_abs | -324 | -0.16% |
| random_hold | -410 | -0.19% |
| intraweek | -418 | -0.20% |
| snake_abs_exit_conv | -476 | -0.23% |
| gold | -822 | -0.47% |

Average per day so far: unified Rs +587, benchmark Rs +553, oracle Rs +357, intramonth Rs +356, random_hold Rs +255, snake_abs_exit Rs +248, snake_abs_exit_conv Rs +172, intraweek Rs +146, benchmark_smallcap Rs +113, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -28, snake_abs_conv Rs -33, snake_viper_wild Rs -67, snake_anaconda Rs -170, snake_viper_tick Rs -193, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -538

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.