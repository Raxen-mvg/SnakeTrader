# Paper trading report

Updated 2026-12-07 12:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,255 | +14.13% | 0 | - | 236 |
| benchmark | 224,763 | +12.38% | 0 | - | 237 |
| intramonth | 216,866 | +8.43% | 0 | - | 235 |
| oracle | 216,524 | +8.26% | 0 | - | 233 |
| random_hold | 212,516 | +6.26% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,932 | +4.97% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,004 | +4.00% | 3 | 67% | 414 |
| intraweek | 207,240 | +3.62% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,014 | -0.49% | 1 | 100% | 255 |
| snake_abs_conv | 198,825 | -0.59% | 1 | 100% | 255 |
| snake_viper_wild | 196,522 | -1.74% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,006 | -4.00% | 18 | 39% | 3,056 |
| snake_anaconda | 191,969 | -4.02% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,277 | -13.36% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,888 (-4.56%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,653 | +2.76% |
| oracle | +3,269 | +1.53% |
| random_hold | +1,549 | +0.73% |
| unified | +1,087 | +0.48% |
| intramonth | +779 | +0.36% |
| benchmark_smallcap | +359 | +0.18% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -161 | -0.07% |
| intraweek | -442 | -0.21% |
| snake_viper_tick | -1,643 | -0.85% |
| snake_anaconda | -1,667 | -0.86% |
| snake_viper_wild | -1,716 | -0.86% |
| snake_abs | -2,579 | -1.28% |
| snake_abs_conv | -2,580 | -1.28% |
| snake_abs_exit_conv | -2,617 | -1.24% |
| snake_abs_exit | -2,881 | -1.35% |

Average per day so far: unified Rs +589, benchmark Rs +516, intramonth Rs +351, oracle Rs +344, random_hold Rs +261, snake_abs_exit Rs +221, snake_abs_exit_conv Rs +178, intraweek Rs +151, benchmark_smallcap Rs +94, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -21, snake_abs_conv Rs -26, snake_viper_wild Rs -87, snake_anaconda Rs -187, snake_viper_tick Rs -216, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -557

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.