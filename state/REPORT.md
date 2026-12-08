# Paper trading report

Updated 2026-12-08 14:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,780 | +14.39% | 0 | - | 236 |
| benchmark | 227,226 | +13.61% | 0 | - | 237 |
| oracle | 217,521 | +8.76% | 0 | - | 233 |
| intramonth | 217,478 | +8.74% | 0 | - | 235 |
| random_hold | 212,530 | +6.26% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,335 | +5.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,829 | +3.91% | 3 | 67% | 414 |
| intraweek | 207,130 | +3.56% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,145 | +2.57% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,568 | -0.72% | 1 | 100% | 255 |
| snake_abs_conv | 198,379 | -0.81% | 1 | 100% | 255 |
| snake_viper_wild | 197,267 | -1.37% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,650 | -3.67% | 18 | 39% | 3,056 |
| snake_anaconda | 192,412 | -3.79% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,573 | -13.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,425 (-4.29%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,415 | +0.63% |
| snake_viper_wild | +661 | +0.34% |
| benchmark_smallcap | +628 | +0.31% |
| snake_viper_tick | +587 | +0.31% |
| snake_abs_exit | +570 | +0.27% |
| intramonth | +348 | +0.16% |
| oracle | +267 | +0.12% |
| unified | +173 | +0.08% |
| snake_anaconda | +163 | +0.09% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| random_hold | -383 | -0.18% |
| intraweek | -421 | -0.20% |
| snake_abs_conv | -434 | -0.22% |
| snake_abs | -437 | -0.22% |
| snake_abs_exit_conv | -566 | -0.27% |
| gold | -871 | -0.50% |

Average per day so far: unified Rs +587, benchmark Rs +556, oracle Rs +358, intramonth Rs +357, random_hold Rs +256, snake_abs_exit Rs +246, snake_abs_exit_conv Rs +170, intraweek Rs +146, benchmark_smallcap Rs +114, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -67, snake_anaconda Rs -172, snake_viper_tick Rs -193, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -539

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.