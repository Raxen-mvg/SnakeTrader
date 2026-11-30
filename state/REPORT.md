# Paper trading report

Updated 2026-11-30 10:21 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,762 | +13.38% | 0 | - | 236 |
| benchmark | 225,199 | +12.60% | 0 | - | 237 |
| intramonth | 213,986 | +6.99% | 0 | - | 235 |
| oracle | 213,171 | +6.58% | 0 | - | 233 |
| random_hold | 211,851 | +5.92% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,782 | +4.89% | 2 | 50% | 345 |
| intraweek | 208,580 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,398 | +4.20% | 2 | 50% | 345 |
| benchmark_smallcap | 203,306 | +1.65% | 0 | - | 237 |
| snake_abs | 202,726 | +1.36% | 1 | 100% | 255 |
| snake_abs_conv | 202,588 | +1.29% | 1 | 100% | 255 |
| nifty_calls | 200,987 | +0.49% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,841 | -1.58% | 17 | 47% | 2,973 |
| snake_anaconda | 195,526 | -2.24% | 3 | 33% | 374 |
| snake_viper_tick | 192,176 | -3.91% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,268 | -14.87% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,735 (-4.63%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,105 | +2.01% |
| snake_viper_wild | +3,986 | +2.07% |
| unified | +3,296 | +1.48% |
| snake_abs_exit_conv | +3,247 | +1.57% |
| snake_abs_conv | +3,074 | +1.54% |
| snake_abs | +3,023 | +1.51% |
| intramonth | +2,824 | +1.34% |
| snake_viper_tick | +2,598 | +1.37% |
| snake_anaconda | +2,501 | +1.30% |
| benchmark_smallcap | +1,861 | +0.92% |
| benchmark | +1,760 | +0.79% |
| oracle | +1,571 | +0.74% |
| intraweek | +685 | +0.33% |
| random_hold | +485 | +0.23% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -362 | -0.21% |
| nifty_calls | -849 | -0.42% |

Average per day so far: unified Rs +622, benchmark Rs +586, intramonth Rs +325, oracle Rs +306, random_hold Rs +276, snake_abs_exit_conv Rs +245, snake_abs_exit Rs +210, intraweek Rs +200, benchmark_smallcap Rs +85, snake_abs Rs +66, snake_abs_conv Rs +65, nifty_calls Rs +23, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -90, snake_anaconda Rs -118, snake_viper_tick Rs -245, snake_nonews Rs -270, snake Rs -289, gold Rs -691

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.