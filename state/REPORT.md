# Paper trading report

Updated 2026-12-07 11:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,342 | +14.17% | 0 | - | 236 |
| benchmark | 225,000 | +12.50% | 0 | - | 237 |
| intramonth | 216,669 | +8.34% | 0 | - | 235 |
| oracle | 216,352 | +8.18% | 0 | - | 233 |
| random_hold | 212,986 | +6.49% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,076 | +5.04% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,929 | +3.96% | 3 | 67% | 414 |
| intraweek | 207,454 | +3.73% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,889 | +1.95% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,993 | -0.50% | 1 | 100% | 255 |
| snake_abs_conv | 198,812 | -0.59% | 1 | 100% | 255 |
| snake_viper_wild | 196,232 | -1.88% | 19 | 42% | 3,269 |
| snake_anaconda | 192,082 | -3.96% | 3 | 33% | 374 |
| snake_viper_tick | 191,716 | -4.14% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,507 | -13.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,869 (-4.57%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,883 | +2.90% |
| oracle | +3,097 | +1.45% |
| random_hold | +2,018 | +0.96% |
| unified | +1,175 | +0.52% |
| intramonth | +582 | +0.27% |
| benchmark_smallcap | +101 | +0.05% |
| benchmark | +76 | +0.03% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -228 | -0.11% |
| snake_anaconda | -1,554 | -0.80% |
| snake_viper_tick | -1,933 | -1.00% |
| snake_viper_wild | -2,005 | -1.01% |
| snake_abs_conv | -2,592 | -1.29% |
| snake_abs | -2,599 | -1.29% |
| snake_abs_exit_conv | -2,691 | -1.28% |
| snake_abs_exit | -2,738 | -1.29% |

Average per day so far: unified Rs +590, benchmark Rs +521, intramonth Rs +347, oracle Rs +341, random_hold Rs +271, snake_abs_exit Rs +224, snake_abs_exit_conv Rs +176, intraweek Rs +155, benchmark_smallcap Rs +88, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -22, snake_abs_conv Rs -26, snake_viper_wild Rs -94, snake_anaconda Rs -184, nifty_calls Rs -220, snake_viper_tick Rs -224, snake_nonews Rs -241, snake Rs -258, gold Rs -552

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.