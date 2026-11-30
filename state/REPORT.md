# Paper trading report

Updated 2026-11-30 13:19 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,331 | +13.16% | 0 | - | 237 |
| unified | 225,876 | +12.94% | 0 | - | 236 |
| intramonth | 213,127 | +6.56% | 0 | - | 235 |
| oracle | 212,355 | +6.18% | 0 | - | 233 |
| random_hold | 210,732 | +5.37% | 14 | 71% | 1,093 |
| intraweek | 207,648 | +3.82% | 45 | 51% | 4,937 |
| nifty_calls | 206,681 | +3.34% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,488 | +2.74% | 2 | 50% | 345 |
| snake_abs_exit | 204,627 | +2.31% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,322 | -0.34% | 1 | 100% | 255 |
| snake_abs_conv | 199,138 | -0.43% | 1 | 100% | 255 |
| snake_viper_wild | 195,096 | -2.45% | 17 | 47% | 2,973 |
| snake_anaconda | 191,882 | -4.06% | 3 | 33% | 374 |
| snake_viper_tick | 190,478 | -4.76% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,085 | -15.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,639 (-5.18%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,845 | +2.40% |
| benchmark | +2,892 | +1.29% |
| unified | +2,410 | +1.08% |
| snake_viper_wild | +2,241 | +1.16% |
| intramonth | +1,965 | +0.93% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +900 | +0.47% |
| oracle | +755 | +0.36% |
| snake_abs_exit | +333 | +0.16% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -247 | -0.12% |
| snake_abs_conv | -375 | -0.19% |
| snake_abs | -382 | -0.19% |
| random_hold | -634 | -0.30% |
| snake_abs_exit_conv | -1,048 | -0.51% |
| snake_anaconda | -1,142 | -0.59% |
| gold | -1,545 | -0.91% |

Average per day so far: benchmark Rs +612, unified Rs +602, intramonth Rs +305, oracle Rs +287, random_hold Rs +250, intraweek Rs +178, nifty_calls Rs +155, snake_abs_exit_conv Rs +137, snake_abs_exit Rs +116, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -17, snake_abs_conv Rs -22, snake_viper_wild Rs -140, snake_anaconda Rs -214, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -719

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.