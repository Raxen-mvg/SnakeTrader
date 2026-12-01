# Paper trading report

Updated 2026-12-01 10:32 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,483 | +13.24% | 0 | - | 236 |
| benchmark | 226,163 | +13.08% | 0 | - | 237 |
| intramonth | 213,753 | +6.88% | 0 | - | 235 |
| oracle | 212,858 | +6.43% | 0 | - | 233 |
| random_hold | 211,249 | +5.62% | 15 | 73% | 1,219 |
| intraweek | 208,430 | +4.21% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,269 | +3.13% | 3 | 67% | 385 |
| snake_abs_exit | 206,233 | +3.12% | 2 | 50% | 345 |
| benchmark_smallcap | 204,696 | +2.35% | 0 | - | 237 |
| nifty_calls | 203,267 | +1.63% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,949 | -0.03% | 1 | 100% | 255 |
| snake_abs_conv | 199,761 | -0.12% | 1 | 100% | 255 |
| snake_viper_wild | 198,644 | -0.68% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,971 | -3.02% | 16 | 44% | 2,768 |
| snake_anaconda | 191,911 | -4.04% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,326 | -16.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,749 (-5.13%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,013 | +1.54% |
| snake_viper_tick | +2,978 | +1.56% |
| snake_abs_exit | +2,234 | +1.09% |
| benchmark_smallcap | +1,558 | +0.77% |
| snake_abs | +1,101 | +0.55% |
| snake_abs_conv | +1,099 | +0.55% |
| snake_abs_exit_conv | +1,086 | +0.53% |
| random_hold | +710 | +0.34% |
| intraweek | +687 | +0.33% |
| snake_anaconda | +500 | +0.26% |
| intramonth | +353 | +0.17% |
| unified | +317 | +0.14% |
| oracle | +261 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -367 | -0.16% |
| gold | -1,069 | -0.64% |
| nifty_calls | -4,250 | -2.05% |

Average per day so far: unified Rs +602, benchmark Rs +595, intramonth Rs +313, oracle Rs +292, random_hold Rs +256, intraweek Rs +192, snake_abs_exit_conv Rs +153, snake_abs_exit Rs +152, benchmark_smallcap Rs +117, nifty_calls Rs +74, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -1, snake_abs_conv Rs -6, snake_viper_wild Rs -38, snake_viper_tick Rs -183, snake_anaconda Rs -207, snake_nonews Rs -264, snake Rs -282, gold Rs -743

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.