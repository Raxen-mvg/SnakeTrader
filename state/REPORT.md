# Paper trading report

Updated 2026-12-07 11:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,317 | +14.16% | 0 | - | 236 |
| benchmark | 225,053 | +12.53% | 0 | - | 237 |
| intramonth | 216,558 | +8.28% | 0 | - | 235 |
| oracle | 216,452 | +8.23% | 0 | - | 233 |
| random_hold | 213,324 | +6.66% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,092 | +5.05% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,829 | +3.91% | 3 | 67% | 414 |
| intraweek | 207,515 | +3.76% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,058 | +2.03% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,970 | -0.52% | 1 | 100% | 255 |
| snake_abs_conv | 198,791 | -0.60% | 1 | 100% | 255 |
| snake_viper_wild | 195,673 | -2.16% | 19 | 42% | 3,269 |
| snake_anaconda | 192,089 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 191,169 | -4.42% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,014 | -13.49% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,934 (-4.53%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,389 | +2.60% |
| oracle | +3,197 | +1.50% |
| random_hold | +2,357 | +1.12% |
| unified | +1,149 | +0.51% |
| intramonth | +470 | +0.22% |
| benchmark_smallcap | +269 | +0.13% |
| benchmark | +130 | +0.06% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -167 | -0.08% |
| snake_anaconda | -1,547 | -0.80% |
| snake_viper_tick | -2,480 | -1.28% |
| snake_viper_wild | -2,564 | -1.29% |
| snake_abs_conv | -2,614 | -1.30% |
| snake_abs | -2,622 | -1.30% |
| snake_abs_exit | -2,721 | -1.28% |
| snake_abs_exit_conv | -2,792 | -1.33% |

Average per day so far: unified Rs +590, benchmark Rs +522, intramonth Rs +345, oracle Rs +343, random_hold Rs +278, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +174, intraweek Rs +157, benchmark_smallcap Rs +92, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -27, snake_viper_wild Rs -108, snake_anaconda Rs -184, nifty_calls Rs -220, snake_viper_tick Rs -239, snake_nonews Rs -241, snake Rs -258, gold Rs -562

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.