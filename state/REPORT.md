# Paper trading report

Updated 2026-12-07 12:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,015 | +14.01% | 0 | - | 236 |
| benchmark | 224,518 | +12.26% | 0 | - | 237 |
| intramonth | 216,479 | +8.24% | 0 | - | 235 |
| oracle | 216,334 | +8.17% | 0 | - | 233 |
| random_hold | 212,207 | +6.10% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,104 | +5.05% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,825 | +3.91% | 3 | 67% | 414 |
| intraweek | 206,868 | +3.43% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,923 | +1.96% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,167 | -0.42% | 1 | 100% | 255 |
| snake_abs_conv | 198,985 | -0.51% | 1 | 100% | 255 |
| snake_viper_wild | 195,348 | -2.33% | 19 | 42% | 3,269 |
| snake_anaconda | 192,193 | -3.90% | 3 | 33% | 374 |
| snake_viper_tick | 190,853 | -4.57% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,326 | -13.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,652 (-4.67%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,702 | +2.79% |
| oracle | +3,079 | +1.44% |
| random_hold | +1,239 | +0.59% |
| unified | +848 | +0.37% |
| intramonth | +392 | +0.18% |
| benchmark_smallcap | +135 | +0.07% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -405 | -0.18% |
| intraweek | -814 | -0.39% |
| snake_anaconda | -1,444 | -0.74% |
| snake_abs_conv | -2,420 | -1.20% |
| snake_abs | -2,426 | -1.20% |
| snake_abs_exit | -2,710 | -1.27% |
| snake_abs_exit_conv | -2,795 | -1.33% |
| snake_viper_tick | -2,796 | -1.44% |
| snake_viper_wild | -2,890 | -1.46% |

Average per day so far: unified Rs +584, benchmark Rs +511, intramonth Rs +343, oracle Rs +340, random_hold Rs +254, snake_abs_exit Rs +225, snake_abs_exit_conv Rs +174, intraweek Rs +143, benchmark_smallcap Rs +89, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -18, snake_abs_conv Rs -23, snake_viper_wild Rs -116, snake_anaconda Rs -182, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -247, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.