# Paper trading report

Updated 2026-12-01 14:52 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,704 | +13.85% | 0 | - | 236 |
| benchmark | 226,782 | +13.39% | 0 | - | 237 |
| intramonth | 214,876 | +7.44% | 0 | - | 235 |
| oracle | 213,016 | +6.51% | 0 | - | 233 |
| random_hold | 212,128 | +6.06% | 15 | 73% | 1,219 |
| intraweek | 209,270 | +4.63% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,558 | +3.78% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,930 | +3.46% | 3 | 67% | 385 |
| benchmark_smallcap | 204,921 | +2.46% | 0 | - | 237 |
| nifty_calls | 204,660 | +2.33% | 3 | 33% | 231 |
| snake_abs | 200,577 | +0.29% | 1 | 100% | 255 |
| snake_abs_conv | 200,376 | +0.19% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,726 | -0.14% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,016 | -2.49% | 16 | 44% | 2,768 |
| snake_anaconda | 192,331 | -3.83% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,789 | -15.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,492 (-4.75%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,096 | +2.09% |
| snake_viper_tick | +4,023 | +2.11% |
| snake_abs_exit | +3,559 | +1.75% |
| benchmark_smallcap | +1,782 | +0.88% |
| snake_abs_exit_conv | +1,747 | +0.85% |
| snake_abs | +1,729 | +0.87% |
| snake_abs_conv | +1,713 | +0.86% |
| random_hold | +1,589 | +0.76% |
| unified | +1,538 | +0.68% |
| intraweek | +1,526 | +0.73% |
| intramonth | +1,476 | +0.69% |
| snake_anaconda | +921 | +0.48% |
| oracle | +420 | +0.20% |
| gold | +395 | +0.23% |
| benchmark | +252 | +0.11% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -2,856 | -1.38% |

Average per day so far: unified Rs +630, benchmark Rs +609, intramonth Rs +338, oracle Rs +296, random_hold Rs +276, intraweek Rs +211, snake_abs_exit Rs +184, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +123, nifty_calls Rs +106, snake_abs Rs +14, snake_abs_conv Rs +9, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -8, snake_viper_tick Rs -151, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.