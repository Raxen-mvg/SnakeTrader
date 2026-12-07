# Paper trading report

Updated 2026-12-07 12:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,291 | +14.14% | 0 | - | 236 |
| benchmark | 224,931 | +12.47% | 0 | - | 237 |
| intramonth | 216,768 | +8.38% | 0 | - | 235 |
| oracle | 216,651 | +8.33% | 0 | - | 233 |
| random_hold | 212,422 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,946 | +4.97% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,146 | +4.07% | 3 | 67% | 414 |
| intraweek | 207,187 | +3.59% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,170 | +2.08% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,274 | -0.36% | 1 | 100% | 255 |
| snake_abs_conv | 199,088 | -0.46% | 1 | 100% | 255 |
| snake_viper_wild | 196,385 | -1.81% | 19 | 42% | 3,269 |
| snake_anaconda | 192,104 | -3.95% | 3 | 33% | 374 |
| snake_viper_tick | 191,881 | -4.06% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,573 | -13.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,893 (-4.55%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,948 | +2.94% |
| oracle | +3,397 | +1.59% |
| random_hold | +1,455 | +0.69% |
| unified | +1,124 | +0.49% |
| intramonth | +680 | +0.32% |
| benchmark_smallcap | +381 | +0.19% |
| benchmark | +8 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -495 | -0.24% |
| snake_anaconda | -1,532 | -0.79% |
| snake_viper_tick | -1,768 | -0.91% |
| snake_viper_wild | -1,853 | -0.94% |
| snake_abs_conv | -2,317 | -1.15% |
| snake_abs | -2,318 | -1.15% |
| snake_abs_exit_conv | -2,474 | -1.18% |
| snake_abs_exit | -2,867 | -1.35% |

Average per day so far: unified Rs +589, benchmark Rs +519, intramonth Rs +349, oracle Rs +347, random_hold Rs +259, snake_abs_exit Rs +221, snake_abs_exit_conv Rs +181, intraweek Rs +150, benchmark_smallcap Rs +95, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -16, snake_abs_conv Rs -20, snake_viper_wild Rs -90, snake_anaconda Rs -184, snake_viper_tick Rs -219, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -551

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.