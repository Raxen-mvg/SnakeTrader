# Paper trading report

Updated 2026-12-03 15:30 IST. Model picks as of 2026-12-01. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,841 | +13.42% | 0 | - | 236 |
| benchmark | 223,959 | +11.98% | 0 | - | 237 |
| intramonth | 216,027 | +8.01% | 0 | - | 235 |
| oracle | 211,990 | +6.00% | 0 | - | 233 |
| random_hold | 210,952 | +5.48% | 15 | 73% | 1,219 |
| snake_abs_exit | 208,316 | +4.16% | 2 | 50% | 345 |
| intraweek | 207,803 | +3.90% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,436 | +3.72% | 3 | 67% | 385 |
| benchmark_smallcap | 204,304 | +2.15% | 0 | - | 237 |
| snake_viper_wild | 202,268 | +1.13% | 17 | 47% | 2,973 |
| snake_abs | 200,175 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,971 | -0.01% | 1 | 100% | 255 |
| snake_viper_tick | 197,530 | -1.24% | 16 | 44% | 2,768 |
| snake_anaconda | 191,887 | -4.06% | 3 | 33% | 374 |
| nifty_calls | 191,790 | -4.11% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,383 | -14.81% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,267 (-5.37%).

Profit on 2026-12-03:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +2,318 | +1.38% |
| benchmark_smallcap | +258 | +0.13% |
| benchmark | +23 | +0.01% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -76 | -0.04% |
| unified | -773 | -0.34% |
| snake_abs_exit | -1,568 | -0.75% |
| snake_abs_exit_conv | -1,617 | -0.77% |
| intraweek | -1,989 | -0.95% |
| snake_abs | -2,028 | -1.00% |
| snake_abs_conv | -2,055 | -1.02% |
| snake_anaconda | -2,199 | -1.13% |
| snake_viper_tick | -2,321 | -1.16% |
| snake_viper_wild | -2,387 | -1.17% |
| oracle | -2,514 | -1.17% |
| random_hold | -2,519 | -1.18% |

Average per day so far: unified Rs +584, benchmark Rs +521, intramonth Rs +348, oracle Rs +261, random_hold Rs +238, snake_abs_exit Rs +193, snake_abs_exit_conv Rs +173, intraweek Rs +170, benchmark_smallcap Rs +102, snake_viper_wild Rs +60, snake_abs Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -1, snake_viper_tick Rs -71, nifty_calls Rs -178, snake_anaconda Rs -198, snake_nonews Rs -252, snake Rs -270, gold Rs -644

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.