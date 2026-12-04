# Paper trading report

Updated 2026-12-04 15:10 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,195 | +13.60% | 0 | - | 236 |
| benchmark | 225,046 | +12.52% | 0 | - | 237 |
| intramonth | 216,184 | +8.09% | 0 | - | 235 |
| snake_abs_exit | 213,192 | +6.60% | 2 | 50% | 345 |
| oracle | 213,172 | +6.59% | 0 | - | 233 |
| random_hold | 211,061 | +5.53% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,804 | +5.40% | 3 | 67% | 414 |
| intraweek | 207,692 | +3.85% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,811 | +1.91% | 0 | - | 237 |
| snake_abs | 201,867 | +0.93% | 1 | 100% | 255 |
| snake_abs_conv | 201,682 | +0.84% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,175 | -0.91% | 19 | 42% | 3,269 |
| snake_anaconda | 193,832 | -3.08% | 3 | 33% | 374 |
| snake_viper_tick | 193,578 | -3.21% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,690 | -15.65% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,652 (-5.17%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,876 | +2.34% |
| snake_abs_exit_conv | +3,368 | +1.62% |
| snake_anaconda | +1,945 | +1.01% |
| snake_abs_conv | +1,711 | +0.86% |
| snake_abs | +1,692 | +0.84% |
| oracle | +1,182 | +0.56% |
| benchmark | +1,086 | +0.48% |
| unified | +353 | +0.16% |
| intramonth | +157 | +0.07% |
| random_hold | +110 | +0.05% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -111 | -0.05% |
| benchmark_smallcap | -493 | -0.24% |
| gold | -1,693 | -0.99% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -3,951 | -2.00% |
| snake_viper_wild | -4,093 | -2.02% |

Average per day so far: unified Rs +579, benchmark Rs +533, intramonth Rs +344, snake_abs_exit Rs +300, oracle Rs +280, snake_abs_exit_conv Rs +246, random_hold Rs +235, intraweek Rs +164, benchmark_smallcap Rs +89, snake_abs Rs +41, snake_abs_conv Rs +38, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -47, snake_anaconda Rs -147, snake_viper_tick Rs -178, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -666

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.