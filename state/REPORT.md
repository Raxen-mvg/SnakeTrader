# Paper trading report

Updated 2026-12-07 12:13 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,191 | +14.10% | 0 | - | 236 |
| benchmark | 224,870 | +12.44% | 0 | - | 237 |
| intramonth | 216,620 | +8.31% | 0 | - | 235 |
| oracle | 216,339 | +8.17% | 0 | - | 233 |
| random_hold | 212,472 | +6.24% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,594 | +5.30% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,191 | +4.10% | 3 | 67% | 414 |
| intraweek | 207,317 | +3.66% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,459 | -0.27% | 1 | 100% | 255 |
| snake_abs_conv | 199,281 | -0.36% | 1 | 100% | 255 |
| snake_viper_wild | 195,511 | -2.24% | 19 | 42% | 3,269 |
| snake_anaconda | 192,492 | -3.75% | 3 | 33% | 374 |
| snake_viper_tick | 191,005 | -4.50% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,277 | -13.36% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,785 (-4.61%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,653 | +2.76% |
| oracle | +3,085 | +1.45% |
| random_hold | +1,505 | +0.71% |
| unified | +1,024 | +0.45% |
| intramonth | +533 | +0.25% |
| benchmark_smallcap | +359 | +0.18% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -54 | -0.02% |
| intraweek | -365 | -0.18% |
| snake_anaconda | -1,145 | -0.59% |
| snake_abs_conv | -2,124 | -1.05% |
| snake_abs | -2,133 | -1.06% |
| snake_abs_exit | -2,219 | -1.04% |
| snake_abs_exit_conv | -2,429 | -1.15% |
| snake_viper_tick | -2,645 | -1.37% |
| snake_viper_wild | -2,726 | -1.38% |

Average per day so far: unified Rs +587, benchmark Rs +518, intramonth Rs +346, oracle Rs +340, random_hold Rs +260, snake_abs_exit Rs +235, snake_abs_exit_conv Rs +182, intraweek Rs +152, benchmark_smallcap Rs +94, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -16, snake_viper_wild Rs -112, snake_anaconda Rs -175, nifty_calls Rs -220, snake_nonews Rs -241, snake_viper_tick Rs -243, snake Rs -258, gold Rs -557

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.