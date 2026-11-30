# Paper trading report

Updated 2026-11-30 15:13 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,545 | +13.27% | 0 | - | 237 |
| unified | 226,444 | +13.22% | 0 | - | 236 |
| intramonth | 213,589 | +6.79% | 0 | - | 235 |
| oracle | 212,144 | +6.07% | 0 | - | 233 |
| random_hold | 210,115 | +5.06% | 14 | 71% | 1,093 |
| nifty_calls | 207,716 | +3.86% | 3 | 33% | 231 |
| intraweek | 206,480 | +3.24% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,223 | +2.61% | 2 | 50% | 345 |
| snake_abs_exit | 204,189 | +2.09% | 2 | 50% | 345 |
| benchmark_smallcap | 203,060 | +1.53% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,816 | -0.59% | 1 | 100% | 255 |
| snake_abs_conv | 198,634 | -0.68% | 1 | 100% | 255 |
| snake_viper_wild | 195,410 | -2.29% | 17 | 47% | 2,973 |
| snake_anaconda | 191,549 | -4.23% | 3 | 33% | 374 |
| snake_viper_tick | 190,780 | -4.61% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,443 | -15.78% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,515 (-5.24%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,880 | +2.91% |
| benchmark | +3,106 | +1.39% |
| unified | +2,978 | +1.33% |
| snake_viper_wild | +2,555 | +1.32% |
| intramonth | +2,428 | +1.15% |
| benchmark_smallcap | +1,614 | +0.80% |
| snake_viper_tick | +1,203 | +0.63% |
| oracle | +544 | +0.26% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -105 | -0.05% |
| snake_abs_conv | -879 | -0.44% |
| snake_abs | -888 | -0.45% |
| random_hold | -1,251 | -0.59% |
| snake_abs_exit_conv | -1,312 | -0.64% |
| intraweek | -1,415 | -0.68% |
| snake_anaconda | -1,475 | -0.76% |
| gold | -2,187 | -1.28% |

Average per day so far: benchmark Rs +617, unified Rs +615, intramonth Rs +316, oracle Rs +282, random_hold Rs +235, nifty_calls Rs +179, intraweek Rs +151, snake_abs_exit_conv Rs +131, snake_abs_exit Rs +105, benchmark_smallcap Rs +78, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -131, snake_anaconda Rs -222, snake_nonews Rs -270, snake_viper_tick Rs -288, snake Rs -289, gold Rs -734

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.