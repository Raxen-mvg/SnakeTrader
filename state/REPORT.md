# Paper trading report

Updated 2026-12-07 15:30 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,607 | +14.30% | 0 | - | 236 |
| benchmark | 225,811 | +12.90% | 0 | - | 237 |
| oracle | 217,254 | +8.63% | 0 | - | 233 |
| intramonth | 217,130 | +8.56% | 0 | - | 235 |
| random_hold | 212,913 | +6.46% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,766 | +5.38% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,395 | +4.20% | 3 | 67% | 414 |
| intraweek | 207,551 | +3.77% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,517 | +2.26% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,005 | -0.50% | 1 | 100% | 255 |
| snake_abs_conv | 198,813 | -0.59% | 1 | 100% | 255 |
| snake_viper_wild | 196,606 | -1.70% | 19 | 42% | 3,269 |
| snake_anaconda | 192,249 | -3.88% | 3 | 33% | 374 |
| snake_viper_tick | 192,063 | -3.97% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 174,444 | -12.78% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,267 (-4.37%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,820 | +3.45% |
| oracle | +3,999 | +1.88% |
| random_hold | +1,946 | +0.92% |
| unified | +1,440 | +0.63% |
| intramonth | +1,042 | +0.48% |
| benchmark | +887 | +0.40% |
| benchmark_smallcap | +729 | +0.36% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -131 | -0.06% |
| snake_anaconda | -1,388 | -0.72% |
| snake_viper_tick | -1,587 | -0.82% |
| snake_viper_wild | -1,631 | -0.82% |
| snake_abs_exit | -2,048 | -0.96% |
| snake_abs_exit_conv | -2,225 | -1.06% |
| snake_abs | -2,588 | -1.28% |
| snake_abs_conv | -2,591 | -1.29% |

Average per day so far: unified Rs +596, benchmark Rs +538, oracle Rs +359, intramonth Rs +357, random_hold Rs +269, snake_abs_exit Rs +239, snake_abs_exit_conv Rs +187, intraweek Rs +157, benchmark_smallcap Rs +103, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -26, snake_viper_wild Rs -85, snake_anaconda Rs -180, snake_viper_tick Rs -215, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.