# Paper trading report

Updated 2026-12-02 09:25 IST. Model picks as of 2026-11-30. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,332 | +13.67% | 0 | - | 236 |
| benchmark | 224,350 | +12.18% | 0 | - | 237 |
| intramonth | 214,345 | +7.17% | 0 | - | 235 |
| oracle | 213,385 | +6.69% | 0 | - | 233 |
| random_hold | 212,849 | +6.42% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,409 | +5.20% | 2 | 50% | 345 |
| snake_abs_exit_conv | 209,398 | +4.70% | 3 | 67% | 385 |
| intraweek | 208,989 | +4.50% | 45 | 51% | 4,937 |
| benchmark_smallcap | 204,584 | +2.29% | 0 | - | 237 |
| snake_viper_wild | 204,497 | +2.25% | 17 | 47% | 2,973 |
| snake_abs | 202,918 | +1.46% | 1 | 100% | 255 |
| snake_abs_conv | 202,759 | +1.38% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 199,688 | -0.16% | 16 | 44% | 2,768 |
| snake_anaconda | 194,700 | -2.65% | 3 | 33% | 374 |
| nifty_calls | 192,419 | -3.79% | 3 | 33% | 231 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,635 | -16.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,122 (-4.94%).

Profit on 2026-12-02:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,403 | +2.20% |
| snake_viper_tick | +4,317 | +2.21% |
| snake_abs_exit | +2,344 | +1.13% |
| snake_abs_exit_conv | +2,099 | +1.01% |
| snake_anaconda | +2,050 | +1.06% |
| snake_abs_conv | +1,830 | +0.91% |
| snake_abs | +1,785 | +0.89% |
| unified | +551 | +0.24% |
| oracle | +526 | +0.25% |
| random_hold | +470 | +0.22% |
| intramonth | +422 | +0.20% |
| intraweek | +228 | +0.11% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark_smallcap | -415 | -0.20% |
| gold | -2,071 | -1.23% |
| benchmark | -2,540 | -1.12% |
| nifty_calls | -13,665 | -6.63% |

Average per day so far: unified Rs +607, benchmark Rs +541, intramonth Rs +319, oracle Rs +297, random_hold Rs +286, snake_abs_exit Rs +248, snake_abs_exit_conv Rs +224, intraweek Rs +200, snake_viper_wild Rs +122, benchmark_smallcap Rs +112, snake_abs Rs +68, snake_abs_conv Rs +66, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_tick Rs -9, snake_anaconda Rs -132, nifty_calls Rs -168, snake_nonews Rs -258, snake Rs -276, gold Rs -741

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.