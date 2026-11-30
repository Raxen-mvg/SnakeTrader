# Paper trading report

Updated 2026-11-30 12:34 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,085 | +13.04% | 0 | - | 236 |
| benchmark | 225,688 | +12.84% | 0 | - | 237 |
| intramonth | 213,311 | +6.66% | 0 | - | 235 |
| oracle | 212,311 | +6.16% | 0 | - | 233 |
| random_hold | 210,917 | +5.46% | 14 | 71% | 1,093 |
| intraweek | 207,564 | +3.78% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,773 | +2.89% | 2 | 50% | 345 |
| snake_abs_exit | 205,143 | +2.57% | 2 | 50% | 345 |
| nifty_calls | 203,674 | +1.84% | 3 | 33% | 231 |
| benchmark_smallcap | 203,105 | +1.55% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,909 | -0.04% | 1 | 100% | 255 |
| snake_abs_conv | 199,732 | -0.13% | 1 | 100% | 255 |
| snake_viper_wild | 195,760 | -2.12% | 17 | 47% | 2,973 |
| snake_anaconda | 192,666 | -3.67% | 3 | 33% | 374 |
| snake_viper_tick | 191,127 | -4.44% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,282 | -15.36% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,763 (-5.12%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,905 | +1.51% |
| unified | +2,620 | +1.17% |
| benchmark | +2,249 | +1.01% |
| intramonth | +2,150 | +1.02% |
| nifty_calls | +1,838 | +0.91% |
| benchmark_smallcap | +1,659 | +0.82% |
| snake_viper_tick | +1,549 | +0.82% |
| snake_abs_exit | +849 | +0.42% |
| oracle | +711 | +0.34% |
| snake_abs_conv | +219 | +0.11% |
| snake_abs | +206 | +0.10% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| intraweek | -332 | -0.16% |
| snake_anaconda | -359 | -0.19% |
| random_hold | -449 | -0.21% |
| snake_abs_exit_conv | -762 | -0.37% |
| gold | -1,348 | -0.79% |

Average per day so far: unified Rs +607, benchmark Rs +597, intramonth Rs +310, oracle Rs +286, random_hold Rs +254, intraweek Rs +176, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +129, nifty_calls Rs +85, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -2, snake_abs_conv Rs -7, snake_viper_wild Rs -121, snake_anaconda Rs -193, snake_nonews Rs -270, snake_viper_tick Rs -277, snake Rs -289, gold Rs -714

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.