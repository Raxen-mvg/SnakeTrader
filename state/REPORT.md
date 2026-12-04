# Paper trading report

Updated 2026-12-04 12:31 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,882 | +13.44% | 0 | - | 236 |
| benchmark | 224,365 | +12.18% | 0 | - | 237 |
| intramonth | 215,725 | +7.86% | 0 | - | 235 |
| oracle | 212,576 | +6.29% | 0 | - | 233 |
| snake_abs_exit | 212,430 | +6.21% | 2 | 50% | 345 |
| random_hold | 211,954 | +5.98% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 209,564 | +4.78% | 3 | 67% | 414 |
| intraweek | 208,200 | +4.10% | 45 | 51% | 4,937 |
| benchmark_smallcap | 202,746 | +1.37% | 0 | - | 237 |
| snake_abs | 200,653 | +0.33% | 1 | 100% | 255 |
| snake_abs_conv | 200,466 | +0.23% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,563 | -1.22% | 19 | 42% | 3,269 |
| snake_anaconda | 192,958 | -3.52% | 3 | 33% | 374 |
| snake_viper_tick | 192,956 | -3.52% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,937 | -15.53% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,355 (-5.32%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,114 | +1.98% |
| snake_abs_exit_conv | +2,128 | +1.03% |
| snake_anaconda | +1,071 | +0.56% |
| random_hold | +1,003 | +0.47% |
| oracle | +585 | +0.28% |
| snake_abs_conv | +495 | +0.25% |
| snake_abs | +477 | +0.24% |
| benchmark | +405 | +0.18% |
| intraweek | +397 | +0.19% |
| unified | +41 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -302 | -0.14% |
| gold | -1,447 | -0.85% |
| benchmark_smallcap | -1,558 | -0.76% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,574 | -2.31% |
| snake_viper_wild | -4,705 | -2.33% |

Average per day so far: unified Rs +572, benchmark Rs +518, intramonth Rs +335, snake_abs_exit Rs +282, oracle Rs +268, random_hold Rs +254, snake_abs_exit_conv Rs +217, intraweek Rs +174, benchmark_smallcap Rs +64, snake_abs Rs +15, snake_abs_conv Rs +11, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -62, snake_anaconda Rs -168, snake_viper_tick Rs -196, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -661

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.