# Paper trading report

Updated 2026-11-30 13:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,239 | +13.12% | 0 | - | 237 |
| unified | 226,010 | +13.01% | 0 | - | 236 |
| intramonth | 213,298 | +6.65% | 0 | - | 235 |
| oracle | 213,098 | +6.55% | 0 | - | 233 |
| random_hold | 210,743 | +5.37% | 14 | 71% | 1,093 |
| intraweek | 207,856 | +3.93% | 45 | 51% | 4,937 |
| nifty_calls | 205,967 | +2.98% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,650 | +2.83% | 2 | 50% | 345 |
| snake_abs_exit | 204,641 | +2.32% | 2 | 50% | 345 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,538 | -0.23% | 1 | 100% | 255 |
| snake_abs_conv | 199,349 | -0.33% | 1 | 100% | 255 |
| snake_viper_wild | 196,616 | -1.69% | 17 | 47% | 2,973 |
| snake_anaconda | 192,111 | -3.94% | 3 | 33% | 374 |
| snake_viper_tick | 191,944 | -4.03% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,920 | -15.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,838 (-5.08%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,131 | +2.05% |
| snake_viper_wild | +3,761 | +1.95% |
| benchmark | +2,800 | +1.25% |
| unified | +2,544 | +1.14% |
| snake_viper_tick | +2,366 | +1.25% |
| intramonth | +2,137 | +1.01% |
| benchmark_smallcap | +1,782 | +0.89% |
| oracle | +1,498 | +0.71% |
| snake_abs_exit | +347 | +0.17% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -39 | -0.02% |
| snake_abs_conv | -164 | -0.08% |
| snake_abs | -166 | -0.08% |
| random_hold | -623 | -0.29% |
| snake_abs_exit_conv | -885 | -0.43% |
| snake_anaconda | -913 | -0.47% |
| gold | -1,710 | -1.00% |

Average per day so far: benchmark Rs +610, unified Rs +605, intramonth Rs +309, oracle Rs +305, random_hold Rs +250, intraweek Rs +183, snake_abs_exit_conv Rs +141, nifty_calls Rs +139, snake_abs_exit Rs +116, benchmark_smallcap Rs +83, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -11, snake_abs_conv Rs -16, snake_viper_wild Rs -97, snake_anaconda Rs -208, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -723

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.