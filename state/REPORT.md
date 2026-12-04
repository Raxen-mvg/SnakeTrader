# Paper trading report

Updated 2026-12-04 12:01 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,145 | +13.07% | 0 | - | 236 |
| benchmark | 224,411 | +12.21% | 0 | - | 237 |
| intramonth | 215,248 | +7.62% | 0 | - | 235 |
| snake_abs_exit | 212,400 | +6.20% | 2 | 50% | 345 |
| oracle | 212,184 | +6.09% | 0 | - | 233 |
| random_hold | 211,704 | +5.85% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,860 | +4.93% | 3 | 67% | 414 |
| intraweek | 207,855 | +3.93% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,712 | +1.36% | 0 | - | 237 |
| snake_abs | 200,387 | +0.19% | 1 | 100% | 255 |
| snake_abs_conv | 200,194 | +0.10% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,634 | -0.18% | 19 | 42% | 3,269 |
| snake_viper_tick | 194,976 | -2.51% | 18 | 39% | 3,056 |
| snake_anaconda | 192,552 | -3.72% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,986 | -15.51% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,026 (-5.49%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,084 | +1.96% |
| snake_abs_exit_conv | +2,424 | +1.17% |
| random_hold | +752 | +0.36% |
| snake_anaconda | +664 | +0.35% |
| benchmark | +451 | +0.20% |
| snake_abs_conv | +223 | +0.11% |
| snake_abs | +212 | +0.11% |
| oracle | +194 | +0.09% |
| intraweek | +52 | +0.03% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -697 | -0.31% |
| intramonth | -779 | -0.36% |
| gold | -1,397 | -0.82% |
| benchmark_smallcap | -1,592 | -0.78% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -2,554 | -1.29% |
| snake_viper_wild | -2,634 | -1.30% |

Average per day so far: unified Rs +556, benchmark Rs +519, intramonth Rs +324, snake_abs_exit Rs +282, oracle Rs +259, random_hold Rs +249, snake_abs_exit_conv Rs +224, intraweek Rs +167, benchmark_smallcap Rs +63, snake_abs Rs +9, snake_abs_conv Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -9, snake_viper_tick Rs -140, snake_anaconda Rs -177, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -660

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.