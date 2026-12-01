# Paper trading report

Updated 2026-12-01 11:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,181 | +13.09% | 0 | - | 236 |
| benchmark | 226,040 | +13.02% | 0 | - | 237 |
| intramonth | 213,199 | +6.60% | 0 | - | 235 |
| oracle | 212,883 | +6.44% | 0 | - | 233 |
| random_hold | 211,093 | +5.55% | 15 | 73% | 1,219 |
| intraweek | 208,110 | +4.05% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,205 | +3.60% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,114 | +3.56% | 3 | 67% | 385 |
| benchmark_smallcap | 204,775 | +2.39% | 0 | - | 237 |
| nifty_calls | 202,196 | +1.10% | 3 | 33% | 231 |
| snake_abs | 200,822 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,636 | +0.32% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,733 | -0.13% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,026 | -2.49% | 16 | 44% | 2,768 |
| snake_anaconda | 192,807 | -3.60% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,046 | -16.48% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,528 (-5.24%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,103 | +2.10% |
| snake_viper_tick | +4,033 | +2.11% |
| snake_abs_exit | +3,206 | +1.57% |
| snake_abs | +1,975 | +0.99% |
| snake_abs_conv | +1,974 | +0.99% |
| snake_abs_exit_conv | +1,931 | +0.94% |
| benchmark_smallcap | +1,637 | +0.81% |
| snake_anaconda | +1,397 | +0.73% |
| random_hold | +554 | +0.26% |
| intraweek | +367 | +0.18% |
| oracle | +286 | +0.14% |
| unified | +15 | +0.01% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -201 | -0.09% |
| benchmark | -490 | -0.22% |
| gold | -1,348 | -0.80% |
| nifty_calls | -5,320 | -2.56% |

Average per day so far: unified Rs +595, benchmark Rs +592, intramonth Rs +300, oracle Rs +293, random_hold Rs +252, intraweek Rs +184, snake_abs_exit Rs +176, snake_abs_exit_conv Rs +174, benchmark_smallcap Rs +119, nifty_calls Rs +50, snake_abs Rs +20, snake_abs_conv Rs +16, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -7, snake_viper_tick Rs -151, snake_anaconda Rs -184, snake_nonews Rs -264, snake Rs -282, gold Rs -749

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.