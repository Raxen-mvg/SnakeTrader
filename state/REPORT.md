# Paper trading report

Updated 2026-12-01 11:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,034 | +13.02% | 0 | - | 236 |
| benchmark | 225,849 | +12.93% | 0 | - | 237 |
| intramonth | 212,959 | +6.48% | 0 | - | 235 |
| oracle | 212,712 | +6.36% | 0 | - | 233 |
| random_hold | 211,211 | +5.61% | 15 | 73% | 1,219 |
| intraweek | 208,318 | +4.16% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,203 | +3.60% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,759 | +3.38% | 3 | 67% | 385 |
| benchmark_smallcap | 204,371 | +2.19% | 0 | - | 237 |
| nifty_calls | 201,265 | +0.63% | 3 | 33% | 231 |
| snake_abs | 200,232 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,036 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,592 | -0.20% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,890 | -2.56% | 16 | 44% | 2,768 |
| snake_anaconda | 192,186 | -3.91% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,375 | -16.31% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,342 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,962 | +2.02% |
| snake_viper_tick | +3,897 | +2.04% |
| snake_abs_exit | +3,205 | +1.57% |
| snake_abs_exit_conv | +1,577 | +0.77% |
| snake_abs | +1,384 | +0.70% |
| snake_abs_conv | +1,373 | +0.69% |
| benchmark_smallcap | +1,233 | +0.61% |
| snake_anaconda | +775 | +0.41% |
| random_hold | +672 | +0.32% |
| intraweek | +575 | +0.28% |
| oracle | +116 | +0.05% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -132 | -0.06% |
| intramonth | -441 | -0.21% |
| benchmark | -681 | -0.30% |
| gold | -1,019 | -0.60% |
| nifty_calls | -6,252 | -3.01% |

Average per day so far: unified Rs +592, benchmark Rs +587, intramonth Rs +295, oracle Rs +289, random_hold Rs +255, intraweek Rs +189, snake_abs_exit Rs +176, snake_abs_exit_conv Rs +165, benchmark_smallcap Rs +109, nifty_calls Rs +29, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -155, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -741

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.