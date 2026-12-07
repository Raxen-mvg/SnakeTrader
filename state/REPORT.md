# Paper trading report

Updated 2026-12-07 12:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,985 | +13.99% | 0 | - | 236 |
| benchmark | 224,556 | +12.28% | 0 | - | 237 |
| intramonth | 216,472 | +8.24% | 0 | - | 235 |
| oracle | 216,291 | +8.14% | 0 | - | 233 |
| random_hold | 212,252 | +6.13% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,154 | +5.08% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,873 | +3.94% | 3 | 67% | 414 |
| intraweek | 206,855 | +3.43% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,990 | +2.00% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,218 | -0.39% | 1 | 100% | 255 |
| snake_abs_conv | 199,037 | -0.48% | 1 | 100% | 255 |
| snake_viper_wild | 195,365 | -2.32% | 19 | 42% | 3,269 |
| snake_anaconda | 192,244 | -3.88% | 3 | 33% | 374 |
| snake_viper_tick | 190,870 | -4.57% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,326 | -13.34% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,651 (-4.67%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,702 | +2.79% |
| oracle | +3,036 | +1.42% |
| random_hold | +1,284 | +0.61% |
| unified | +818 | +0.36% |
| intramonth | +385 | +0.18% |
| benchmark_smallcap | +202 | +0.10% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -367 | -0.16% |
| intraweek | -827 | -0.40% |
| snake_anaconda | -1,392 | -0.72% |
| snake_abs_conv | -2,368 | -1.18% |
| snake_abs | -2,374 | -1.18% |
| snake_abs_exit | -2,659 | -1.25% |
| snake_abs_exit_conv | -2,747 | -1.30% |
| snake_viper_tick | -2,779 | -1.44% |
| snake_viper_wild | -2,872 | -1.45% |

Average per day so far: unified Rs +583, benchmark Rs +512, intramonth Rs +343, oracle Rs +339, random_hold Rs +255, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +175, intraweek Rs +143, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -17, snake_abs_conv Rs -21, snake_viper_wild Rs -116, snake_anaconda Rs -180, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -247, snake Rs -258, gold Rs -556

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.