# Paper trading report

Updated 2026-12-07 11:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,257 | +14.13% | 0 | - | 236 |
| benchmark | 225,161 | +12.58% | 0 | - | 237 |
| intramonth | 216,261 | +8.13% | 0 | - | 235 |
| oracle | 216,160 | +8.08% | 0 | - | 233 |
| random_hold | 213,252 | +6.63% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,334 | +5.17% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,450 | +4.22% | 3 | 67% | 414 |
| intraweek | 207,459 | +3.73% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,945 | +1.97% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,256 | -0.37% | 1 | 100% | 255 |
| snake_abs_conv | 199,076 | -0.46% | 1 | 100% | 255 |
| snake_viper_wild | 197,334 | -1.33% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,794 | -3.60% | 18 | 39% | 3,056 |
| snake_anaconda | 192,201 | -3.90% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,948 | -13.53% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,782 (-4.61%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,324 | +2.56% |
| oracle | +2,905 | +1.36% |
| random_hold | +2,284 | +1.08% |
| unified | +1,089 | +0.48% |
| benchmark | +237 | +0.10% |
| intramonth | +174 | +0.08% |
| benchmark_smallcap | +157 | +0.08% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -223 | -0.11% |
| snake_viper_tick | -855 | -0.44% |
| snake_viper_wild | -904 | -0.46% |
| snake_anaconda | -1,435 | -0.74% |
| snake_abs_exit_conv | -2,170 | -1.03% |
| snake_abs_conv | -2,328 | -1.16% |
| snake_abs | -2,336 | -1.16% |
| snake_abs_exit | -2,479 | -1.17% |

Average per day so far: unified Rs +589, benchmark Rs +524, intramonth Rs +339, oracle Rs +337, random_hold Rs +276, snake_abs_exit Rs +230, snake_abs_exit_conv Rs +188, intraweek Rs +155, benchmark_smallcap Rs +90, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -16, snake_abs_conv Rs -21, snake_viper_wild Rs -67, snake_anaconda Rs -181, snake_viper_tick Rs -195, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -564

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.