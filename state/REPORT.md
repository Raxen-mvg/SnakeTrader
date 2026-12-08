# Paper trading report

Updated 2026-12-08 13:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,891 | +14.45% | 0 | - | 236 |
| benchmark | 227,203 | +13.60% | 0 | - | 237 |
| oracle | 217,851 | +8.93% | 0 | - | 233 |
| intramonth | 217,543 | +8.77% | 0 | - | 235 |
| random_hold | 212,327 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,538 | +5.27% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,962 | +3.48% | 3 | 67% | 414 |
| intraweek | 206,870 | +3.44% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,425 | +2.71% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,087 | -0.96% | 1 | 100% | 255 |
| snake_abs_conv | 197,882 | -1.06% | 1 | 100% | 255 |
| snake_viper_wild | 197,037 | -1.48% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,425 | -3.79% | 18 | 39% | 3,056 |
| snake_anaconda | 191,659 | -4.17% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,819 | -13.09% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,530 (-4.24%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,392 | +0.62% |
| benchmark_smallcap | +908 | +0.44% |
| oracle | +597 | +0.28% |
| snake_viper_wild | +430 | +0.22% |
| intramonth | +413 | +0.19% |
| snake_viper_tick | +362 | +0.19% |
| unified | +284 | +0.12% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -227 | -0.11% |
| random_hold | -586 | -0.28% |
| snake_anaconda | -590 | -0.31% |
| gold | -625 | -0.36% |
| intraweek | -681 | -0.33% |
| snake_abs | -918 | -0.46% |
| snake_abs_conv | -931 | -0.47% |
| snake_abs_exit_conv | -1,433 | -0.69% |

Average per day so far: unified Rs +590, benchmark Rs +555, oracle Rs +364, intramonth Rs +358, random_hold Rs +252, snake_abs_exit Rs +229, snake_abs_exit_conv Rs +151, intraweek Rs +140, benchmark_smallcap Rs +121, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -41, snake_abs_conv Rs -46, snake_viper_wild Rs -72, snake_anaconda Rs -190, snake_viper_tick Rs -199, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -534

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.