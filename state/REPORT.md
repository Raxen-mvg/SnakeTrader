# Paper trading report

Updated 2026-12-04 12:22 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,895 | +13.45% | 0 | - | 236 |
| benchmark | 224,434 | +12.22% | 0 | - | 237 |
| intramonth | 215,959 | +7.98% | 0 | - | 235 |
| oracle | 212,422 | +6.21% | 0 | - | 233 |
| snake_abs_exit | 212,277 | +6.14% | 2 | 50% | 345 |
| random_hold | 211,908 | +5.95% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,481 | +4.74% | 3 | 67% | 414 |
| intraweek | 208,199 | +4.10% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,735 | +1.37% | 0 | - | 237 |
| snake_abs | 200,460 | +0.23% | 1 | 100% | 255 |
| snake_abs_conv | 200,270 | +0.14% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,155 | -0.92% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,533 | -3.23% | 18 | 39% | 3,056 |
| snake_anaconda | 192,634 | -3.68% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,183 | -15.41% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,358 (-5.32%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,961 | +1.90% |
| snake_abs_exit_conv | +2,046 | +0.99% |
| random_hold | +956 | +0.45% |
| snake_anaconda | +746 | +0.39% |
| benchmark | +474 | +0.21% |
| oracle | +432 | +0.20% |
| intraweek | +396 | +0.19% |
| snake_abs_conv | +299 | +0.15% |
| snake_abs | +285 | +0.14% |
| unified | +54 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -68 | -0.03% |
| gold | -1,200 | -0.70% |
| benchmark_smallcap | -1,569 | -0.77% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,997 | -2.02% |
| snake_viper_wild | -4,112 | -2.03% |

Average per day so far: unified Rs +572, benchmark Rs +520, intramonth Rs +340, snake_abs_exit Rs +279, oracle Rs +264, random_hold Rs +253, snake_abs_exit_conv Rs +215, intraweek Rs +174, benchmark_smallcap Rs +64, snake_abs Rs +10, snake_abs_conv Rs +6, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -47, snake_anaconda Rs -175, snake_viper_tick Rs -180, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -656

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.