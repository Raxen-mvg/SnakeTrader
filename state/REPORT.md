# Paper trading report

Updated 2026-11-30 14:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 225,768 | +12.88% | 0 | - | 236 |
| intramonth | 212,892 | +6.45% | 0 | - | 235 |
| oracle | 212,603 | +6.30% | 0 | - | 233 |
| random_hold | 210,654 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,378 | +3.69% | 45 | 51% | 4,937 |
| nifty_calls | 205,658 | +2.83% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,495 | +2.75% | 2 | 50% | 345 |
| snake_abs_exit | 204,500 | +2.25% | 2 | 50% | 345 |
| benchmark_smallcap | 203,284 | +1.64% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,375 | -0.31% | 1 | 100% | 255 |
| snake_abs_conv | 199,187 | -0.41% | 1 | 100% | 255 |
| snake_viper_wild | 195,668 | -2.17% | 17 | 47% | 2,973 |
| snake_anaconda | 191,873 | -4.06% | 3 | 33% | 374 |
| snake_viper_tick | 191,029 | -4.49% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,608 | -15.70% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,598 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,822 | +1.89% |
| snake_viper_wild | +2,813 | +1.46% |
| benchmark | +2,754 | +1.23% |
| unified | +2,303 | +1.03% |
| benchmark_smallcap | +1,838 | +0.91% |
| intramonth | +1,731 | +0.82% |
| snake_viper_tick | +1,451 | +0.77% |
| oracle | +1,003 | +0.47% |
| snake_abs_exit | +206 | +0.10% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -326 | -0.16% |
| snake_abs | -329 | -0.17% |
| intraweek | -518 | -0.25% |
| random_hold | -711 | -0.34% |
| snake_abs_exit_conv | -1,040 | -0.50% |
| snake_anaconda | -1,152 | -0.60% |
| gold | -2,022 | -1.19% |

Average per day so far: benchmark Rs +609, unified Rs +599, intramonth Rs +300, oracle Rs +293, random_hold Rs +248, intraweek Rs +172, snake_abs_exit_conv Rs +137, nifty_calls Rs +132, snake_abs_exit Rs +112, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -15, snake_abs_conv Rs -20, snake_viper_wild Rs -124, snake_anaconda Rs -214, snake_nonews Rs -270, snake_viper_tick Rs -280, snake Rs -289, gold Rs -730

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.