# Paper trading report

Updated 2026-12-07 11:58 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,324 | +14.16% | 0 | - | 236 |
| benchmark | 224,877 | +12.44% | 0 | - | 237 |
| intramonth | 216,669 | +8.33% | 0 | - | 235 |
| oracle | 216,305 | +8.15% | 0 | - | 233 |
| random_hold | 212,596 | +6.30% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,098 | +5.05% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,902 | +3.95% | 3 | 67% | 414 |
| intraweek | 207,142 | +3.57% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,945 | +1.97% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,133 | -0.43% | 1 | 100% | 255 |
| snake_abs_conv | 198,953 | -0.52% | 1 | 100% | 255 |
| snake_viper_wild | 195,272 | -2.36% | 19 | 42% | 3,269 |
| snake_anaconda | 192,226 | -3.89% | 3 | 33% | 374 |
| snake_viper_tick | 190,783 | -4.61% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,326 | -13.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,807 (-4.60%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,702 | +2.79% |
| oracle | +3,050 | +1.43% |
| random_hold | +1,628 | +0.77% |
| unified | +1,157 | +0.51% |
| intramonth | +581 | +0.27% |
| benchmark_smallcap | +157 | +0.08% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -46 | -0.02% |
| intraweek | -540 | -0.26% |
| snake_anaconda | -1,410 | -0.73% |
| snake_abs_conv | -2,452 | -1.22% |
| snake_abs | -2,459 | -1.22% |
| snake_abs_exit | -2,715 | -1.28% |
| snake_abs_exit_conv | -2,719 | -1.29% |
| snake_viper_tick | -2,867 | -1.48% |
| snake_viper_wild | -2,966 | -1.50% |

Average per day so far: unified Rs +590, benchmark Rs +518, intramonth Rs +347, oracle Rs +340, random_hold Rs +262, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +176, intraweek Rs +149, benchmark_smallcap Rs +90, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -19, snake_abs_conv Rs -23, snake_viper_wild Rs -118, snake_anaconda Rs -181, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -249, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.