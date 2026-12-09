# Paper trading report

Updated 2026-12-09 12:31 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,526 | +14.26% | 0 | - | 236 |
| benchmark | 226,576 | +13.29% | 0 | - | 237 |
| intramonth | 217,367 | +8.68% | 0 | - | 235 |
| oracle | 216,129 | +8.06% | 1 | 0% | 279 |
| random_hold | 213,042 | +6.52% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,323 | +5.66% | 2 | 50% | 345 |
| intraweek | 208,111 | +4.05% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,657 | +3.83% | 3 | 67% | 414 |
| benchmark_smallcap | 205,728 | +2.86% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,730 | -0.64% | 1 | 100% | 255 |
| snake_abs_conv | 198,542 | -0.73% | 1 | 100% | 255 |
| snake_viper_wild | 194,296 | -2.85% | 19 | 42% | 3,269 |
| snake_anaconda | 191,781 | -4.11% | 3 | 33% | 374 |
| snake_viper_tick | 189,768 | -5.12% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,521 | -13.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,252 (-4.37%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +974 | +0.47% |
| benchmark_smallcap | +841 | +0.41% |
| random_hold | +480 | +0.23% |
| snake_abs_exit | +293 | +0.14% |
| snake_abs_conv | +173 | +0.09% |
| snake_abs | +170 | +0.09% |
| snake_abs_exit_conv | +5 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| benchmark | -145 | -0.06% |
| intramonth | -169 | -0.08% |
| unified | -274 | -0.12% |
| snake_anaconda | -502 | -0.26% |
| gold | -1,167 | -0.67% |
| oracle | -1,365 | -0.63% |
| snake_viper_tick | -1,910 | -1.00% |
| snake_viper_wild | -1,964 | -1.00% |

Average per day so far: unified Rs +571, benchmark Rs +532, intramonth Rs +347, oracle Rs +323, random_hold Rs +261, snake_abs_exit Rs +241, snake_abs_exit_conv Rs +163, intraweek Rs +162, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -136, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -262, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.