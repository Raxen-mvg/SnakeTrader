# Paper trading report

Updated 2026-11-30 14:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 225,785 | +12.89% | 0 | - | 236 |
| intramonth | 212,975 | +6.49% | 0 | - | 235 |
| oracle | 212,603 | +6.30% | 0 | - | 233 |
| random_hold | 210,472 | +5.24% | 14 | 71% | 1,093 |
| intraweek | 206,777 | +3.39% | 45 | 51% | 4,937 |
| nifty_calls | 205,794 | +2.90% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,572 | +2.79% | 2 | 50% | 345 |
| snake_abs_exit | 204,549 | +2.27% | 2 | 50% | 345 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,422 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,240 | -0.38% | 1 | 100% | 255 |
| snake_viper_wild | 195,558 | -2.22% | 17 | 47% | 2,973 |
| snake_anaconda | 191,923 | -4.04% | 3 | 33% | 374 |
| snake_viper_tick | 190,921 | -4.54% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,547 (-5.23%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,958 | +1.96% |
| benchmark | +2,754 | +1.23% |
| snake_viper_wild | +2,703 | +1.40% |
| unified | +2,320 | +1.04% |
| benchmark_smallcap | +1,816 | +0.90% |
| intramonth | +1,814 | +0.86% |
| snake_viper_tick | +1,343 | +0.71% |
| oracle | +1,003 | +0.47% |
| snake_abs_exit | +255 | +0.12% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -273 | -0.14% |
| snake_abs | -281 | -0.14% |
| random_hold | -894 | -0.42% |
| snake_abs_exit_conv | -963 | -0.47% |
| snake_anaconda | -1,102 | -0.57% |
| intraweek | -1,118 | -0.54% |
| gold | -1,989 | -1.17% |

Average per day so far: benchmark Rs +609, unified Rs +600, intramonth Rs +302, oracle Rs +293, random_hold Rs +244, intraweek Rs +158, snake_abs_exit_conv Rs +139, nifty_calls Rs +135, snake_abs_exit Rs +114, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -14, snake_abs_conv Rs -19, snake_viper_wild Rs -127, snake_anaconda Rs -213, snake_nonews Rs -270, snake_viper_tick Rs -284, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.