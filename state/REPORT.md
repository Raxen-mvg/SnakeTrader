# Paper trading report

Updated 2026-11-30 10:11 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,877 | +12.94% | 0 | - | 236 |
| benchmark | 224,855 | +12.43% | 0 | - | 237 |
| intramonth | 213,253 | +6.63% | 0 | - | 235 |
| oracle | 212,997 | +6.50% | 0 | - | 233 |
| random_hold | 211,632 | +5.82% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,013 | +4.51% | 2 | 50% | 345 |
| intraweek | 208,138 | +4.07% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,783 | +3.89% | 2 | 50% | 345 |
| benchmark_smallcap | 203,172 | +1.59% | 0 | - | 237 |
| snake_abs | 202,918 | +1.46% | 1 | 100% | 255 |
| snake_abs_conv | 202,778 | +1.39% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| nifty_calls | 199,829 | -0.09% | 3 | 33% | 231 |
| snake_viper_wild | 195,784 | -2.11% | 17 | 47% | 2,973 |
| snake_anaconda | 195,540 | -2.23% | 3 | 33% | 374 |
| snake_viper_tick | 191,141 | -4.43% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,252 | -14.87% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,355 (-4.82%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,489 | +1.71% |
| snake_abs_conv | +3,265 | +1.64% |
| snake_abs | +3,214 | +1.61% |
| snake_viper_wild | +2,929 | +1.52% |
| snake_anaconda | +2,515 | +1.30% |
| snake_abs_exit_conv | +2,478 | +1.20% |
| unified | +2,412 | +1.08% |
| intramonth | +2,092 | +0.99% |
| benchmark_smallcap | +1,726 | +0.86% |
| snake_viper_tick | +1,563 | +0.82% |
| benchmark | +1,415 | +0.63% |
| oracle | +1,397 | +0.66% |
| random_hold | +266 | +0.13% |
| intraweek | +243 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -378 | -0.22% |
| nifty_calls | -2,007 | -0.99% |

Average per day so far: unified Rs +602, benchmark Rs +578, intramonth Rs +308, oracle Rs +302, random_hold Rs +271, snake_abs_exit_conv Rs +225, snake_abs_exit Rs +195, intraweek Rs +189, benchmark_smallcap Rs +81, snake_abs Rs +71, snake_abs_conv Rs +69, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, nifty_calls Rs -4, snake_anaconda Rs -117, snake_viper_wild Rs -120, snake_nonews Rs -270, snake_viper_tick Rs -277, snake Rs -289, gold Rs -692

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.