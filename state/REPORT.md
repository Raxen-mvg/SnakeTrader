# Paper trading report

Updated 2026-11-30 15:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,560 | +13.28% | 0 | - | 237 |
| unified | 226,195 | +13.10% | 0 | - | 236 |
| intramonth | 213,443 | +6.72% | 0 | - | 235 |
| oracle | 212,462 | +6.23% | 0 | - | 233 |
| random_hold | 210,647 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 208,031 | +4.02% | 45 | 51% | 4,937 |
| nifty_calls | 207,516 | +3.76% | 3 | 33% | 231 |
| snake_abs_exit_conv | 204,739 | +2.37% | 2 | 50% | 345 |
| snake_abs_exit | 203,866 | +1.93% | 2 | 50% | 345 |
| benchmark_smallcap | 202,578 | +1.29% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,827 | -0.59% | 1 | 100% | 255 |
| snake_abs_conv | 198,641 | -0.68% | 1 | 100% | 255 |
| snake_viper_wild | 195,333 | -2.33% | 17 | 47% | 2,973 |
| snake_anaconda | 191,318 | -4.34% | 3 | 33% | 374 |
| snake_viper_tick | 190,705 | -4.65% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,197 | -15.90% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,625 (-5.19%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,680 | +2.81% |
| benchmark | +3,121 | +1.40% |
| unified | +2,729 | +1.22% |
| snake_viper_wild | +2,478 | +1.28% |
| intramonth | +2,282 | +1.08% |
| benchmark_smallcap | +1,132 | +0.56% |
| snake_viper_tick | +1,127 | +0.59% |
| oracle | +862 | +0.41% |
| intraweek | +136 | +0.07% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -428 | -0.21% |
| random_hold | -719 | -0.34% |
| snake_abs_conv | -872 | -0.44% |
| snake_abs | -877 | -0.44% |
| snake_anaconda | -1,706 | -0.88% |
| snake_abs_exit_conv | -1,796 | -0.87% |
| gold | -2,433 | -1.43% |

Average per day so far: benchmark Rs +618, unified Rs +609, intramonth Rs +313, oracle Rs +290, random_hold Rs +248, intraweek Rs +187, nifty_calls Rs +175, snake_abs_exit_conv Rs +118, snake_abs_exit Rs +97, benchmark_smallcap Rs +66, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -133, snake_anaconda Rs -228, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -290, gold Rs -740

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.