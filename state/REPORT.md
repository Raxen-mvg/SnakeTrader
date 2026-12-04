# Paper trading report

Updated 2026-12-04 15:07 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,191 | +13.60% | 0 | - | 236 |
| benchmark | 225,008 | +12.50% | 0 | - | 237 |
| intramonth | 216,171 | +8.09% | 0 | - | 235 |
| oracle | 213,154 | +6.58% | 0 | - | 233 |
| snake_abs_exit | 213,149 | +6.58% | 2 | 50% | 345 |
| random_hold | 211,022 | +5.51% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,796 | +5.40% | 3 | 67% | 414 |
| intraweek | 207,697 | +3.85% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,777 | +1.89% | 0 | - | 237 |
| snake_abs | 201,903 | +0.95% | 1 | 100% | 255 |
| snake_abs_conv | 201,716 | +0.86% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,107 | -0.95% | 19 | 42% | 3,269 |
| snake_anaconda | 193,856 | -3.07% | 3 | 33% | 374 |
| snake_viper_tick | 193,515 | -3.24% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,657 | -15.67% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,634 (-5.18%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,833 | +2.32% |
| snake_abs_exit_conv | +3,361 | +1.62% |
| snake_anaconda | +1,969 | +1.03% |
| snake_abs_conv | +1,745 | +0.87% |
| snake_abs | +1,728 | +0.86% |
| oracle | +1,164 | +0.55% |
| benchmark | +1,048 | +0.47% |
| unified | +349 | +0.15% |
| intramonth | +144 | +0.07% |
| random_hold | +70 | +0.03% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -106 | -0.05% |
| benchmark_smallcap | -527 | -0.26% |
| gold | -1,726 | -1.01% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,015 | -2.03% |
| snake_viper_wild | -4,161 | -2.06% |

Average per day so far: unified Rs +579, benchmark Rs +532, intramonth Rs +344, snake_abs_exit Rs +299, oracle Rs +280, snake_abs_exit_conv Rs +245, random_hold Rs +235, intraweek Rs +164, benchmark_smallcap Rs +88, snake_abs Rs +42, snake_abs_conv Rs +39, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -49, snake_anaconda Rs -146, snake_viper_tick Rs -180, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.