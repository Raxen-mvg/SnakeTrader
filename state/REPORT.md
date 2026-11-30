# Paper trading report

Updated 2026-11-30 14:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 225,899 | +12.95% | 0 | - | 236 |
| intramonth | 213,148 | +6.57% | 0 | - | 235 |
| oracle | 212,684 | +6.34% | 0 | - | 233 |
| random_hold | 210,651 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 206,874 | +3.44% | 45 | 51% | 4,937 |
| nifty_calls | 205,573 | +2.79% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,221 | +2.61% | 2 | 50% | 345 |
| snake_abs_exit | 204,238 | +2.12% | 2 | 50% | 345 |
| benchmark_smallcap | 203,351 | +1.68% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,030 | -0.48% | 1 | 100% | 255 |
| snake_abs_conv | 198,844 | -0.58% | 1 | 100% | 255 |
| snake_viper_wild | 195,553 | -2.22% | 17 | 47% | 2,973 |
| snake_anaconda | 191,562 | -4.22% | 3 | 33% | 374 |
| snake_viper_tick | 190,916 | -4.54% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,624 | -15.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,601 (-5.20%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +3,737 | +1.85% |
| benchmark | +2,754 | +1.23% |
| snake_viper_wild | +2,698 | +1.40% |
| unified | +2,434 | +1.09% |
| intramonth | +1,987 | +0.94% |
| benchmark_smallcap | +1,906 | +0.95% |
| snake_viper_tick | +1,339 | +0.71% |
| oracle | +1,084 | +0.51% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -56 | -0.03% |
| snake_abs_conv | -669 | -0.34% |
| snake_abs | -674 | -0.34% |
| random_hold | -715 | -0.34% |
| intraweek | -1,021 | -0.49% |
| snake_abs_exit_conv | -1,314 | -0.64% |
| snake_anaconda | -1,462 | -0.76% |
| gold | -2,006 | -1.18% |

Average per day so far: benchmark Rs +609, unified Rs +602, intramonth Rs +306, oracle Rs +295, random_hold Rs +248, intraweek Rs +160, snake_abs_exit_conv Rs +131, nifty_calls Rs +130, snake_abs_exit Rs +106, benchmark_smallcap Rs +86, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -24, snake_abs_conv Rs -29, snake_viper_wild Rs -127, snake_anaconda Rs -222, snake_nonews Rs -270, snake_viper_tick Rs -284, snake Rs -289, gold Rs -730

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.