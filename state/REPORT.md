# Paper trading report

Updated 2026-12-01 14:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,430 | +13.21% | 0 | - | 236 |
| benchmark | 226,232 | +13.12% | 0 | - | 237 |
| intramonth | 213,457 | +6.73% | 0 | - | 235 |
| oracle | 211,829 | +5.92% | 0 | - | 233 |
| random_hold | 211,181 | +5.59% | 15 | 73% | 1,219 |
| intraweek | 208,201 | +4.10% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,490 | +3.75% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,941 | +3.47% | 3 | 67% | 385 |
| benchmark_smallcap | 204,506 | +2.25% | 0 | - | 237 |
| nifty_calls | 202,187 | +1.09% | 3 | 33% | 231 |
| snake_abs | 200,688 | +0.34% | 1 | 100% | 255 |
| snake_abs_conv | 200,486 | +0.24% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,654 | -0.67% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,985 | -3.01% | 16 | 44% | 2,768 |
| snake_anaconda | 192,158 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,428 (-5.29%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,491 | +1.71% |
| snake_viper_wild | +3,024 | +1.55% |
| snake_viper_tick | +2,992 | +1.57% |
| snake_abs | +1,840 | +0.93% |
| snake_abs_conv | +1,823 | +0.92% |
| snake_abs_exit_conv | +1,758 | +0.86% |
| benchmark_smallcap | +1,368 | +0.67% |
| snake_anaconda | +748 | +0.39% |
| random_hold | +642 | +0.30% |
| intraweek | +458 | +0.22% |
| unified | +264 | +0.12% |
| gold | +263 | +0.16% |
| intramonth | +57 | +0.03% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -298 | -0.13% |
| oracle | -767 | -0.36% |
| nifty_calls | -5,329 | -2.57% |

Average per day so far: unified Rs +601, benchmark Rs +596, intramonth Rs +306, oracle Rs +269, random_hold Rs +254, intraweek Rs +186, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +113, nifty_calls Rs +50, snake_abs Rs +16, snake_abs_conv Rs +12, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -37, snake_viper_tick Rs -182, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -712

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.