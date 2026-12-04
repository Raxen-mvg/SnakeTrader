# Paper trading report

Updated 2026-12-04 12:52 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,105 | +13.55% | 0 | - | 236 |
| benchmark | 224,311 | +12.16% | 0 | - | 237 |
| intramonth | 215,829 | +7.91% | 0 | - | 235 |
| oracle | 212,608 | +6.30% | 0 | - | 233 |
| snake_abs_exit | 212,431 | +6.21% | 2 | 50% | 345 |
| random_hold | 211,699 | +5.85% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,682 | +4.84% | 3 | 67% | 414 |
| intraweek | 207,963 | +3.98% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,690 | +1.34% | 0 | - | 237 |
| snake_abs | 200,773 | +0.39% | 1 | 100% | 255 |
| snake_abs_conv | 200,589 | +0.29% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,102 | -1.45% | 19 | 42% | 3,269 |
| snake_anaconda | 193,105 | -3.45% | 3 | 33% | 374 |
| snake_viper_tick | 192,516 | -3.74% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,372 (-5.31%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,115 | +1.98% |
| snake_abs_exit_conv | +2,246 | +1.08% |
| snake_anaconda | +1,218 | +0.64% |
| random_hold | +748 | +0.35% |
| snake_abs_conv | +618 | +0.31% |
| oracle | +617 | +0.29% |
| snake_abs | +598 | +0.30% |
| benchmark | +352 | +0.16% |
| unified | +264 | +0.12% |
| intraweek | +160 | +0.08% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -198 | -0.09% |
| benchmark_smallcap | -1,614 | -0.79% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -5,014 | -2.54% |
| snake_viper_wild | -5,165 | -2.55% |

Average per day so far: unified Rs +577, benchmark Rs +517, intramonth Rs +337, snake_abs_exit Rs +283, oracle Rs +268, random_hold Rs +249, snake_abs_exit_conv Rs +220, intraweek Rs +169, benchmark_smallcap Rs +63, snake_abs Rs +17, snake_abs_conv Rs +13, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -74, snake_anaconda Rs -164, snake_viper_tick Rs -208, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.