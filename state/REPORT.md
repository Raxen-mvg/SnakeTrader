# Paper trading report

Updated 2026-12-01 11:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,927 | +12.96% | 0 | - | 236 |
| benchmark | 225,803 | +12.90% | 0 | - | 237 |
| intramonth | 212,864 | +6.43% | 0 | - | 235 |
| oracle | 212,673 | +6.34% | 0 | - | 233 |
| random_hold | 211,331 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,442 | +4.22% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,150 | +3.58% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,732 | +3.37% | 3 | 67% | 385 |
| benchmark_smallcap | 204,327 | +2.16% | 0 | - | 237 |
| nifty_calls | 200,479 | +0.24% | 3 | 33% | 231 |
| snake_abs | 200,200 | +0.10% | 1 | 100% | 255 |
| snake_abs_conv | 200,005 | +0.00% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,592 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,890 | -2.56% | 16 | 44% | 2,768 |
| snake_anaconda | 192,153 | -3.92% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,013 | -16.49% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,255 (-5.37%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,962 | +2.02% |
| snake_viper_tick | +3,897 | +2.04% |
| snake_abs_exit | +3,151 | +1.54% |
| snake_abs_exit_conv | +1,549 | +0.76% |
| snake_abs | +1,353 | +0.68% |
| snake_abs_conv | +1,343 | +0.68% |
| benchmark_smallcap | +1,188 | +0.58% |
| random_hold | +792 | +0.38% |
| snake_anaconda | +743 | +0.39% |
| intraweek | +699 | +0.34% |
| oracle | +76 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -239 | -0.11% |
| intramonth | -536 | -0.25% |
| benchmark | -727 | -0.32% |
| gold | -1,381 | -0.82% |
| nifty_calls | -7,037 | -3.39% |

Average per day so far: unified Rs +589, benchmark Rs +586, intramonth Rs +292, oracle Rs +288, random_hold Rs +258, intraweek Rs +192, snake_abs_exit Rs +174, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +108, nifty_calls Rs +11, snake_abs Rs +5, snake_abs_conv Rs +0, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -201, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.