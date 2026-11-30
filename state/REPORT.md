# Paper trading report

Updated 2026-11-30 11:09 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,422 | +13.21% | 0 | - | 236 |
| benchmark | 225,428 | +12.71% | 0 | - | 237 |
| intramonth | 213,769 | +6.88% | 0 | - | 235 |
| oracle | 212,711 | +6.36% | 0 | - | 233 |
| random_hold | 210,844 | +5.42% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,213 | +4.11% | 2 | 50% | 345 |
| snake_abs_exit | 207,472 | +3.74% | 2 | 50% | 345 |
| intraweek | 207,319 | +3.66% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,306 | +1.65% | 0 | - | 237 |
| nifty_calls | 202,256 | +1.13% | 3 | 33% | 231 |
| snake_abs | 201,626 | +0.81% | 1 | 100% | 255 |
| snake_abs_conv | 201,469 | +0.73% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,298 | -1.85% | 17 | 47% | 2,973 |
| snake_anaconda | 194,458 | -2.77% | 3 | 33% | 374 |
| snake_viper_tick | 191,650 | -4.17% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,150 | -15.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,188 (-4.91%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,443 | +1.78% |
| snake_abs_exit | +3,179 | +1.56% |
| unified | +2,957 | +1.32% |
| intramonth | +2,608 | +1.24% |
| snake_viper_tick | +2,072 | +1.09% |
| benchmark | +1,989 | +0.89% |
| snake_abs_conv | +1,956 | +0.98% |
| snake_abs | +1,922 | +0.96% |
| benchmark_smallcap | +1,861 | +0.92% |
| snake_abs_exit_conv | +1,678 | +0.81% |
| snake_anaconda | +1,433 | +0.74% |
| oracle | +1,111 | +0.53% |
| nifty_calls | +420 | +0.21% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| random_hold | -522 | -0.25% |
| intraweek | -577 | -0.28% |
| gold | -1,480 | -0.87% |

Average per day so far: unified Rs +614, benchmark Rs +591, intramonth Rs +320, oracle Rs +296, random_hold Rs +252, snake_abs_exit_conv Rs +205, snake_abs_exit Rs +187, intraweek Rs +170, benchmark_smallcap Rs +85, nifty_calls Rs +52, snake_abs Rs +40, snake_abs_conv Rs +37, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -106, snake_anaconda Rs -146, snake_viper_tick Rs -261, snake_nonews Rs -270, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.