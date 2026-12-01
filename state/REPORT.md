# Paper trading report

Updated 2026-12-01 13:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,323 | +13.16% | 0 | - | 236 |
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| intramonth | 213,278 | +6.64% | 0 | - | 235 |
| oracle | 212,026 | +6.01% | 0 | - | 233 |
| random_hold | 211,425 | +5.71% | 15 | 73% | 1,219 |
| intraweek | 208,876 | +4.44% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,318 | +3.66% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,952 | +3.48% | 3 | 67% | 385 |
| benchmark_smallcap | 204,573 | +2.29% | 0 | - | 237 |
| nifty_calls | 201,992 | +1.00% | 3 | 33% | 231 |
| snake_abs | 200,456 | +0.23% | 1 | 100% | 255 |
| snake_abs_conv | 200,265 | +0.13% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,442 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,779 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,291 | -3.85% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,279 | -15.86% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,475 (-5.26%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,319 | +1.63% |
| snake_viper_wild | +2,812 | +1.44% |
| snake_viper_tick | +2,786 | +1.46% |
| snake_abs_exit_conv | +1,770 | +0.86% |
| snake_abs | +1,608 | +0.81% |
| snake_abs_conv | +1,603 | +0.81% |
| benchmark_smallcap | +1,435 | +0.71% |
| intraweek | +1,133 | +0.55% |
| random_hold | +886 | +0.42% |
| snake_anaconda | +881 | +0.46% |
| unified | +157 | +0.07% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -115 | -0.07% |
| intramonth | -122 | -0.06% |
| benchmark | -337 | -0.15% |
| oracle | -570 | -0.27% |
| nifty_calls | -5,524 | -2.66% |

Average per day so far: unified Rs +598, benchmark Rs +595, intramonth Rs +302, oracle Rs +273, random_hold Rs +260, intraweek Rs +202, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +170, benchmark_smallcap Rs +114, nifty_calls Rs +45, snake_abs Rs +11, snake_abs_conv Rs +6, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -721

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.