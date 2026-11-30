# Paper trading report

Updated 2026-11-30 15:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,530 | +13.27% | 0 | - | 237 |
| unified | 226,012 | +13.01% | 0 | - | 236 |
| intramonth | 213,291 | +6.64% | 0 | - | 235 |
| oracle | 212,161 | +6.08% | 0 | - | 233 |
| random_hold | 210,060 | +5.03% | 14 | 71% | 1,093 |
| nifty_calls | 207,516 | +3.76% | 3 | 33% | 231 |
| intraweek | 206,562 | +3.28% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,227 | +2.61% | 2 | 50% | 345 |
| snake_abs_exit | 204,221 | +2.11% | 2 | 50% | 345 |
| benchmark_smallcap | 202,903 | +1.45% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,931 | -0.54% | 1 | 100% | 255 |
| snake_abs_conv | 198,748 | -0.63% | 1 | 100% | 255 |
| snake_viper_wild | 196,448 | -1.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,781 | -4.11% | 16 | 44% | 2,768 |
| snake_anaconda | 191,758 | -4.12% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,427 | -15.79% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,403 (-5.30%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +5,680 | +2.81% |
| snake_viper_wild | +3,593 | +1.86% |
| benchmark | +3,091 | +1.38% |
| unified | +2,547 | +1.14% |
| snake_viper_tick | +2,203 | +1.16% |
| intramonth | +2,129 | +1.01% |
| benchmark_smallcap | +1,457 | +0.72% |
| oracle | +561 | +0.27% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -73 | -0.04% |
| snake_abs_conv | -765 | -0.38% |
| snake_abs | -773 | -0.39% |
| snake_anaconda | -1,267 | -0.66% |
| random_hold | -1,305 | -0.62% |
| snake_abs_exit_conv | -1,308 | -0.63% |
| intraweek | -1,334 | -0.64% |
| gold | -2,203 | -1.29% |

Average per day so far: benchmark Rs +617, unified Rs +605, intramonth Rs +309, oracle Rs +283, random_hold Rs +234, nifty_calls Rs +175, intraweek Rs +153, snake_abs_exit_conv Rs +131, snake_abs_exit Rs +106, benchmark_smallcap Rs +74, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -101, snake_anaconda Rs -217, snake_viper_tick Rs -257, snake_nonews Rs -270, snake Rs -289, gold Rs -734

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.