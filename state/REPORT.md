# Paper trading report

Updated 2026-12-08 14:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,800 | +14.40% | 0 | - | 236 |
| benchmark | 227,195 | +13.60% | 0 | - | 237 |
| oracle | 217,744 | +8.87% | 0 | - | 233 |
| intramonth | 217,427 | +8.71% | 0 | - | 235 |
| random_hold | 212,391 | +6.20% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,287 | +5.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,907 | +3.95% | 3 | 67% | 414 |
| intraweek | 206,891 | +3.45% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,888 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,693 | -0.65% | 1 | 100% | 255 |
| snake_viper_wild | 197,183 | -1.41% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,575 | -3.71% | 18 | 39% | 3,056 |
| snake_anaconda | 192,491 | -3.75% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,918 | -13.04% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,459 (-4.27%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,385 | +0.61% |
| benchmark_smallcap | +751 | +0.37% |
| snake_viper_wild | +577 | +0.29% |
| snake_abs_exit | +522 | +0.25% |
| snake_viper_tick | +512 | +0.27% |
| oracle | +490 | +0.23% |
| intramonth | +298 | +0.14% |
| snake_anaconda | +243 | +0.13% |
| unified | +193 | +0.09% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -116 | -0.06% |
| snake_abs_conv | -120 | -0.06% |
| snake_abs_exit_conv | -488 | -0.23% |
| random_hold | -522 | -0.24% |
| gold | -526 | -0.30% |
| intraweek | -659 | -0.32% |

Average per day so far: unified Rs +588, benchmark Rs +555, oracle Rs +362, intramonth Rs +356, random_hold Rs +253, snake_abs_exit Rs +245, snake_abs_exit_conv Rs +172, intraweek Rs +141, benchmark_smallcap Rs +117, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -24, snake_abs_conv Rs -28, snake_viper_wild Rs -69, snake_anaconda Rs -171, snake_viper_tick Rs -195, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.