# Paper trading report

Updated 2026-12-01 11:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,818 | +12.91% | 0 | - | 236 |
| benchmark | 225,734 | +12.87% | 0 | - | 237 |
| intramonth | 212,704 | +6.35% | 0 | - | 235 |
| oracle | 212,485 | +6.24% | 0 | - | 233 |
| random_hold | 211,170 | +5.58% | 15 | 73% | 1,219 |
| intraweek | 208,236 | +4.12% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,609 | +3.81% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,990 | +3.50% | 3 | 67% | 385 |
| benchmark_smallcap | 204,327 | +2.16% | 0 | - | 237 |
| nifty_calls | 201,150 | +0.57% | 3 | 33% | 231 |
| snake_abs | 200,358 | +0.18% | 1 | 100% | 255 |
| snake_abs_conv | 200,161 | +0.08% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,592 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,890 | -2.56% | 16 | 44% | 2,768 |
| snake_anaconda | 192,265 | -3.87% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,013 | -16.49% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,215 (-5.39%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,962 | +2.02% |
| snake_viper_tick | +3,897 | +2.04% |
| snake_abs_exit | +3,610 | +1.77% |
| snake_abs_exit_conv | +1,808 | +0.88% |
| snake_abs | +1,510 | +0.76% |
| snake_abs_conv | +1,499 | +0.75% |
| benchmark_smallcap | +1,188 | +0.58% |
| snake_anaconda | +855 | +0.45% |
| random_hold | +631 | +0.30% |
| intraweek | +492 | +0.24% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -112 | -0.05% |
| unified | -348 | -0.15% |
| intramonth | -695 | -0.33% |
| benchmark | -796 | -0.35% |
| gold | -1,381 | -0.82% |
| nifty_calls | -6,366 | -3.07% |

Average per day so far: unified Rs +587, benchmark Rs +585, intramonth Rs +289, oracle Rs +284, random_hold Rs +254, intraweek Rs +187, snake_abs_exit Rs +186, snake_abs_exit_conv Rs +170, benchmark_smallcap Rs +108, nifty_calls Rs +26, snake_abs Rs +9, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.