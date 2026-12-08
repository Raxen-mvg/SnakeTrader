# Paper trading report

Updated 2026-12-08 15:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,720 | +14.36% | 0 | - | 236 |
| benchmark | 226,767 | +13.38% | 0 | - | 237 |
| intramonth | 217,487 | +8.74% | 0 | - | 235 |
| oracle | 217,386 | +8.69% | 1 | 0% | 279 |
| random_hold | 212,526 | +6.26% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,208 | +5.60% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,855 | +3.93% | 3 | 67% | 414 |
| intraweek | 206,688 | +3.34% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,954 | +2.48% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,600 | -0.70% | 1 | 100% | 255 |
| snake_abs_conv | 198,410 | -0.80% | 1 | 100% | 255 |
| snake_viper_wild | 197,036 | -1.48% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,430 | -3.79% | 18 | 39% | 3,056 |
| snake_anaconda | 192,318 | -3.84% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,655 | -13.17% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,363 (-4.32%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +956 | +0.42% |
| snake_abs_exit | +442 | +0.21% |
| benchmark_smallcap | +437 | +0.21% |
| snake_viper_wild | +429 | +0.22% |
| snake_viper_tick | +367 | +0.19% |
| intramonth | +357 | +0.16% |
| oracle | +132 | +0.06% |
| unified | +113 | +0.05% |
| snake_anaconda | +70 | +0.04% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| random_hold | -387 | -0.18% |
| snake_abs_conv | -403 | -0.20% |
| snake_abs | -404 | -0.20% |
| snake_abs_exit_conv | -541 | -0.26% |
| gold | -789 | -0.45% |
| intraweek | -863 | -0.42% |

Average per day so far: unified Rs +586, benchmark Rs +546, intramonth Rs +357, oracle Rs +355, random_hold Rs +256, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +171, intraweek Rs +136, benchmark_smallcap Rs +110, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -72, snake_anaconda Rs -175, snake_viper_tick Rs -199, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -538

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.