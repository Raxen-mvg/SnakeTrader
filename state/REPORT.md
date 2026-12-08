# Paper trading report

Updated 2026-12-08 14:52 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,632 | +14.32% | 0 | - | 236 |
| benchmark | 227,096 | +13.55% | 0 | - | 237 |
| oracle | 217,475 | +8.74% | 0 | - | 233 |
| intramonth | 217,303 | +8.65% | 0 | - | 235 |
| random_hold | 212,316 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,212 | +5.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,685 | +3.84% | 3 | 67% | 414 |
| intraweek | 206,968 | +3.48% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,078 | +2.54% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,431 | -0.79% | 1 | 100% | 255 |
| snake_abs_conv | 198,242 | -0.88% | 1 | 100% | 255 |
| snake_viper_wild | 196,722 | -1.64% | 19 | 42% | 3,269 |
| snake_anaconda | 192,255 | -3.87% | 3 | 33% | 374 |
| snake_viper_tick | 192,119 | -3.94% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,704 | -13.15% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,310 (-4.35%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,285 | +0.57% |
| benchmark_smallcap | +560 | +0.27% |
| snake_abs_exit | +446 | +0.21% |
| oracle | +221 | +0.10% |
| intramonth | +174 | +0.08% |
| snake_viper_wild | +116 | +0.06% |
| snake_viper_tick | +56 | +0.03% |
| unified | +25 | +0.01% |
| snake_anaconda | +7 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_conv | -571 | -0.29% |
| snake_abs | -574 | -0.29% |
| intraweek | -582 | -0.28% |
| random_hold | -597 | -0.28% |
| snake_abs_exit_conv | -710 | -0.34% |
| gold | -740 | -0.42% |

Average per day so far: unified Rs +584, benchmark Rs +553, oracle Rs +357, intramonth Rs +353, random_hold Rs +251, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +167, intraweek Rs +142, benchmark_smallcap Rs +113, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -33, snake_abs_conv Rs -38, snake_viper_wild Rs -80, snake_anaconda Rs -176, snake_viper_tick Rs -207, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.