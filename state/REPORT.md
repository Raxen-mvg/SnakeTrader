# Paper trading report

Updated 2026-12-01 09:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 227,241 | +13.62% | 0 | - | 237 |
| unified | 226,560 | +13.28% | 0 | - | 236 |
| intramonth | 213,726 | +6.86% | 0 | - | 235 |
| oracle | 213,177 | +6.59% | 0 | - | 233 |
| random_hold | 211,324 | +5.66% | 15 | 73% | 1,219 |
| nifty_calls | 209,341 | +4.67% | 3 | 33% | 231 |
| intraweek | 208,127 | +4.06% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,065 | +3.53% | 3 | 67% | 385 |
| snake_abs_exit | 206,671 | +3.34% | 2 | 50% | 345 |
| benchmark_smallcap | 205,022 | +2.51% | 0 | - | 237 |
| snake_abs | 200,875 | +0.44% | 1 | 100% | 255 |
| snake_abs_conv | 200,696 | +0.35% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,888 | -0.56% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,210 | -2.90% | 16 | 44% | 2,768 |
| snake_anaconda | 193,258 | -3.37% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,079 | -16.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,363 (-4.82%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,258 | +1.67% |
| snake_viper_tick | +3,218 | +1.69% |
| snake_abs_exit | +2,673 | +1.31% |
| snake_abs_conv | +2,033 | +1.02% |
| snake_abs | +2,028 | +1.02% |
| benchmark_smallcap | +1,883 | +0.93% |
| snake_abs_exit_conv | +1,882 | +0.92% |
| snake_anaconda | +1,847 | +0.96% |
| nifty_calls | +1,825 | +0.88% |
| random_hold | +784 | +0.37% |
| benchmark | +711 | +0.31% |
| oracle | +581 | +0.27% |
| unified | +394 | +0.17% |
| intraweek | +383 | +0.18% |
| intramonth | +327 | +0.15% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -1,315 | -0.78% |

Average per day so far: benchmark Rs +619, unified Rs +604, intramonth Rs +312, oracle Rs +299, random_hold Rs +257, nifty_calls Rs +212, intraweek Rs +185, snake_abs_exit_conv Rs +172, snake_abs_exit Rs +163, benchmark_smallcap Rs +126, snake_abs Rs +21, snake_abs_conv Rs +17, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -31, snake_anaconda Rs -173, snake_viper_tick Rs -175, snake_nonews Rs -264, snake Rs -282, gold Rs -748

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.