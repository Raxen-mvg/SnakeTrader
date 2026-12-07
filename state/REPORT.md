# Paper trading report

Updated 2026-12-07 12:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,356 | +14.18% | 0 | - | 236 |
| benchmark | 224,939 | +12.47% | 0 | - | 237 |
| intramonth | 216,829 | +8.41% | 0 | - | 235 |
| oracle | 216,503 | +8.25% | 0 | - | 233 |
| random_hold | 212,455 | +6.23% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,092 | +5.05% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,374 | +4.19% | 3 | 67% | 414 |
| intraweek | 207,088 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,024 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,036 | -0.48% | 1 | 100% | 255 |
| snake_abs_conv | 198,854 | -0.57% | 1 | 100% | 255 |
| snake_viper_wild | 197,274 | -1.36% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,744 | -3.63% | 18 | 39% | 3,056 |
| snake_anaconda | 192,131 | -3.94% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,293 | -13.35% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,874 (-4.56%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,669 | +2.77% |
| oracle | +3,248 | +1.52% |
| random_hold | +1,487 | +0.70% |
| unified | +1,189 | +0.52% |
| intramonth | +742 | +0.34% |
| benchmark_smallcap | +235 | +0.12% |
| benchmark | +15 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -594 | -0.29% |
| snake_viper_tick | -905 | -0.47% |
| snake_viper_wild | -963 | -0.49% |
| snake_anaconda | -1,505 | -0.78% |
| snake_abs_exit_conv | -2,246 | -1.07% |
| snake_abs_conv | -2,550 | -1.27% |
| snake_abs | -2,556 | -1.27% |
| snake_abs_exit | -2,721 | -1.28% |

Average per day so far: unified Rs +591, benchmark Rs +520, intramonth Rs +351, oracle Rs +344, random_hold Rs +259, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +186, intraweek Rs +148, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -21, snake_abs_conv Rs -25, snake_viper_wild Rs -68, snake_anaconda Rs -183, snake_viper_tick Rs -196, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.