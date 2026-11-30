# Paper trading report

Updated 2026-11-30 13:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,316 | +13.16% | 0 | - | 237 |
| unified | 225,960 | +12.98% | 0 | - | 236 |
| intramonth | 213,136 | +6.57% | 0 | - | 235 |
| oracle | 212,740 | +6.37% | 0 | - | 233 |
| random_hold | 210,801 | +5.40% | 14 | 71% | 1,093 |
| intraweek | 207,784 | +3.89% | 45 | 51% | 4,937 |
| nifty_calls | 206,938 | +3.47% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,987 | +2.99% | 2 | 50% | 345 |
| snake_abs_exit | 204,810 | +2.40% | 2 | 50% | 345 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,558 | -0.22% | 1 | 100% | 255 |
| snake_abs_conv | 199,371 | -0.31% | 1 | 100% | 255 |
| snake_viper_wild | 195,673 | -2.16% | 17 | 47% | 2,973 |
| snake_anaconda | 192,027 | -3.99% | 3 | 33% | 374 |
| snake_viper_tick | 191,034 | -4.48% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,920 | -15.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,768 (-5.12%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,102 | +2.53% |
| benchmark | +2,876 | +1.29% |
| snake_viper_wild | +2,818 | +1.46% |
| unified | +2,495 | +1.12% |
| intramonth | +1,975 | +0.94% |
| benchmark_smallcap | +1,816 | +0.90% |
| snake_viper_tick | +1,456 | +0.77% |
| oracle | +1,140 | +0.54% |
| snake_abs_exit | +516 | +0.25% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -112 | -0.05% |
| snake_abs_conv | -142 | -0.07% |
| snake_abs | -146 | -0.07% |
| snake_abs_exit_conv | -548 | -0.27% |
| random_hold | -565 | -0.27% |
| snake_anaconda | -997 | -0.52% |
| gold | -1,710 | -1.00% |

Average per day so far: benchmark Rs +612, unified Rs +604, intramonth Rs +305, oracle Rs +296, random_hold Rs +251, intraweek Rs +181, nifty_calls Rs +161, snake_abs_exit_conv Rs +150, snake_abs_exit Rs +120, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -11, snake_abs_conv Rs -16, snake_viper_wild Rs -124, snake_anaconda Rs -210, snake_nonews Rs -270, snake_viper_tick Rs -280, snake Rs -289, gold Rs -723

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.