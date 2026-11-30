# Paper trading report

Updated 2026-11-30 15:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,910 | +13.46% | 0 | - | 236 |
| benchmark | 226,538 | +13.27% | 0 | - | 237 |
| intramonth | 214,010 | +7.00% | 0 | - | 235 |
| oracle | 212,319 | +6.16% | 0 | - | 233 |
| random_hold | 210,064 | +5.03% | 14 | 71% | 1,093 |
| nifty_calls | 207,630 | +3.81% | 3 | 33% | 231 |
| intraweek | 206,440 | +3.22% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,040 | +2.52% | 2 | 50% | 345 |
| snake_abs_exit | 204,102 | +2.05% | 2 | 50% | 345 |
| benchmark_smallcap | 203,127 | +1.56% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,790 | -0.60% | 1 | 100% | 255 |
| snake_abs_conv | 198,607 | -0.70% | 1 | 100% | 255 |
| snake_viper_wild | 195,458 | -2.27% | 17 | 47% | 2,973 |
| snake_anaconda | 191,490 | -4.25% | 3 | 33% | 374 |
| snake_viper_tick | 190,827 | -4.59% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,460 | -15.77% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,661 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,794 | +2.87% |
| unified | +3,445 | +1.54% |
| benchmark | +3,098 | +1.39% |
| intramonth | +2,848 | +1.35% |
| snake_viper_wild | +2,603 | +1.35% |
| benchmark_smallcap | +1,682 | +0.83% |
| snake_viper_tick | +1,250 | +0.66% |
| oracle | +719 | +0.34% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -192 | -0.09% |
| snake_abs_conv | -906 | -0.45% |
| snake_abs | -914 | -0.46% |
| random_hold | -1,302 | -0.62% |
| intraweek | -1,456 | -0.70% |
| snake_abs_exit_conv | -1,495 | -0.72% |
| snake_anaconda | -1,534 | -0.80% |
| gold | -2,170 | -1.27% |

Average per day so far: unified Rs +626, benchmark Rs +617, intramonth Rs +326, oracle Rs +286, random_hold Rs +234, nifty_calls Rs +177, intraweek Rs +150, snake_abs_exit_conv Rs +126, snake_abs_exit Rs +103, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -130, snake_anaconda Rs -224, snake_nonews Rs -270, snake_viper_tick Rs -287, snake Rs -289, gold Rs -733

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.