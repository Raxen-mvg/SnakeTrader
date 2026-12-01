# Paper trading report

Updated 2026-12-01 14:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,447 | +13.22% | 0 | - | 236 |
| benchmark | 226,117 | +13.06% | 0 | - | 237 |
| intramonth | 213,445 | +6.72% | 0 | - | 235 |
| oracle | 212,188 | +6.09% | 0 | - | 233 |
| random_hold | 211,357 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,337 | +4.17% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,396 | +3.70% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,828 | +3.41% | 3 | 67% | 385 |
| benchmark_smallcap | 204,461 | +2.23% | 0 | - | 237 |
| nifty_calls | 201,457 | +0.73% | 3 | 33% | 231 |
| snake_abs | 200,644 | +0.32% | 1 | 100% | 255 |
| snake_abs_conv | 200,442 | +0.22% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,651 | -0.17% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,943 | -2.53% | 16 | 44% | 2,768 |
| snake_anaconda | 192,274 | -3.86% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,328 | -15.84% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,452 (-5.27%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,021 | +2.06% |
| snake_viper_tick | +3,950 | +2.07% |
| snake_abs_exit | +3,397 | +1.67% |
| snake_abs | +1,797 | +0.90% |
| snake_abs_conv | +1,780 | +0.90% |
| snake_abs_exit_conv | +1,645 | +0.80% |
| benchmark_smallcap | +1,323 | +0.65% |
| snake_anaconda | +864 | +0.45% |
| random_hold | +818 | +0.39% |
| intraweek | +594 | +0.29% |
| unified | +281 | +0.12% |
| intramonth | +46 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -66 | -0.04% |
| oracle | -408 | -0.19% |
| benchmark | -413 | -0.18% |
| nifty_calls | -6,059 | -2.92% |

Average per day so far: unified Rs +601, benchmark Rs +594, intramonth Rs +306, oracle Rs +277, random_hold Rs +258, intraweek Rs +189, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +167, benchmark_smallcap Rs +112, nifty_calls Rs +33, snake_abs Rs +15, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -153, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -720

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.