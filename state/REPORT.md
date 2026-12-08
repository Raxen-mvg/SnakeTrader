# Paper trading report

Updated 2026-12-08 15:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,269 | +14.13% | 0 | - | 236 |
| benchmark | 226,622 | +13.31% | 0 | - | 237 |
| oracle | 217,162 | +8.58% | 1 | 0% | 279 |
| intramonth | 217,060 | +8.53% | 0 | - | 235 |
| random_hold | 212,435 | +6.22% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,898 | +5.45% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,596 | +3.80% | 3 | 67% | 414 |
| intraweek | 206,783 | +3.39% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,820 | +2.41% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,567 | -0.72% | 1 | 100% | 255 |
| snake_abs_conv | 198,376 | -0.81% | 1 | 100% | 255 |
| snake_viper_wild | 196,008 | -2.00% | 19 | 42% | 3,269 |
| snake_anaconda | 192,285 | -3.86% | 3 | 33% | 374 |
| snake_viper_tick | 191,438 | -4.28% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,655 | -13.17% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,111 (-4.44%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +811 | +0.36% |
| benchmark_smallcap | +303 | +0.15% |
| snake_abs_exit | +132 | +0.06% |
| snake_anaconda | +36 | +0.02% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intramonth | -70 | -0.03% |
| oracle | -92 | -0.04% |
| unified | -338 | -0.15% |
| snake_abs_conv | -437 | -0.22% |
| snake_abs | -437 | -0.22% |
| random_hold | -478 | -0.23% |
| snake_viper_wild | -599 | -0.30% |
| snake_viper_tick | -624 | -0.33% |
| intraweek | -767 | -0.37% |
| gold | -789 | -0.45% |
| snake_abs_exit_conv | -799 | -0.38% |

Average per day so far: unified Rs +577, benchmark Rs +543, oracle Rs +350, intramonth Rs +348, random_hold Rs +254, snake_abs_exit Rs +237, snake_abs_exit_conv Rs +165, intraweek Rs +138, benchmark_smallcap Rs +107, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -97, snake_anaconda Rs -175, nifty_calls Rs -215, snake_viper_tick Rs -225, snake_nonews Rs -236, snake Rs -253, gold Rs -538

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.