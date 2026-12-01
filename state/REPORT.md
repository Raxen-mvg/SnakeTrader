# Paper trading report

Updated 2026-12-01 14:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,521 | +13.76% | 0 | - | 236 |
| benchmark | 226,775 | +13.39% | 0 | - | 237 |
| intramonth | 214,694 | +7.35% | 0 | - | 235 |
| oracle | 212,999 | +6.50% | 0 | - | 233 |
| random_hold | 212,026 | +6.01% | 15 | 73% | 1,219 |
| intraweek | 209,122 | +4.56% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,770 | +3.88% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,127 | +3.56% | 3 | 67% | 385 |
| benchmark_smallcap | 204,932 | +2.47% | 0 | - | 237 |
| nifty_calls | 204,786 | +2.39% | 3 | 33% | 231 |
| snake_abs | 200,754 | +0.38% | 1 | 100% | 255 |
| snake_abs_conv | 200,554 | +0.28% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,877 | -0.06% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,161 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 192,531 | -3.73% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,789 | -15.61% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,426 (-4.79%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,246 | +2.17% |
| snake_viper_tick | +4,168 | +2.18% |
| snake_abs_exit | +3,772 | +1.85% |
| snake_abs_exit_conv | +1,944 | +0.95% |
| snake_abs | +1,907 | +0.96% |
| snake_abs_conv | +1,892 | +0.95% |
| benchmark_smallcap | +1,794 | +0.88% |
| random_hold | +1,487 | +0.71% |
| intraweek | +1,379 | +0.66% |
| unified | +1,355 | +0.60% |
| intramonth | +1,294 | +0.61% |
| snake_anaconda | +1,121 | +0.58% |
| oracle | +403 | +0.19% |
| gold | +395 | +0.23% |
| benchmark | +245 | +0.11% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -2,731 | -1.32% |

Average per day so far: unified Rs +625, benchmark Rs +609, intramonth Rs +334, oracle Rs +295, random_hold Rs +273, intraweek Rs +207, snake_abs_exit Rs +190, snake_abs_exit_conv Rs +174, benchmark_smallcap Rs +123, nifty_calls Rs +109, snake_abs Rs +18, snake_abs_conv Rs +14, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -3, snake_viper_tick Rs -147, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.