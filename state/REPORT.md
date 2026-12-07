# Paper trading report

Updated 2026-12-07 13:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,591 | +14.29% | 0 | - | 236 |
| benchmark | 224,893 | +12.45% | 0 | - | 237 |
| oracle | 217,152 | +8.58% | 0 | - | 233 |
| intramonth | 217,026 | +8.51% | 0 | - | 235 |
| random_hold | 212,443 | +6.22% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,722 | +5.36% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,908 | +4.45% | 3 | 67% | 414 |
| intraweek | 207,088 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,293 | +2.15% | 0 | - | 237 |
| snake_abs | 200,205 | +0.10% | 1 | 100% | 255 |
| snake_abs_conv | 200,020 | +0.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,664 | -2.17% | 19 | 42% | 3,269 |
| snake_anaconda | 192,962 | -3.52% | 3 | 33% | 374 |
| snake_viper_tick | 191,182 | -4.41% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,126 (-4.44%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,064 | +3.00% |
| oracle | +3,898 | +1.83% |
| random_hold | +1,475 | +0.70% |
| unified | +1,424 | +0.63% |
| intramonth | +938 | +0.43% |
| benchmark_smallcap | +504 | +0.25% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -31 | -0.01% |
| intraweek | -594 | -0.29% |
| snake_anaconda | -675 | -0.35% |
| snake_abs_conv | -1,385 | -0.69% |
| snake_abs | -1,387 | -0.69% |
| snake_abs_exit_conv | -1,712 | -0.81% |
| snake_abs_exit | -2,091 | -0.98% |
| snake_viper_tick | -2,468 | -1.27% |
| snake_viper_wild | -2,574 | -1.30% |

Average per day so far: unified Rs +596, benchmark Rs +519, oracle Rs +357, intramonth Rs +355, random_hold Rs +259, snake_abs_exit Rs +238, snake_abs_exit_conv Rs +198, intraweek Rs +148, benchmark_smallcap Rs +98, snake_abs Rs +4, snake_abs_conv Rs +0, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -108, snake_anaconda Rs -164, nifty_calls Rs -220, snake_viper_tick Rs -238, snake_nonews Rs -241, snake Rs -258, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.