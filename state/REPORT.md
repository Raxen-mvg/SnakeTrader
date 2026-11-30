# Paper trading report

Updated 2026-11-30 10:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,896 | +12.95% | 0 | - | 236 |
| benchmark | 224,916 | +12.46% | 0 | - | 237 |
| intramonth | 213,208 | +6.60% | 0 | - | 235 |
| oracle | 213,071 | +6.54% | 0 | - | 233 |
| random_hold | 211,667 | +5.83% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,590 | +4.29% | 2 | 50% | 345 |
| intraweek | 208,161 | +4.08% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,289 | +3.65% | 2 | 50% | 345 |
| benchmark_smallcap | 203,564 | +1.78% | 0 | - | 237 |
| snake_abs | 202,073 | +1.04% | 1 | 100% | 255 |
| snake_abs_conv | 201,918 | +0.96% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| nifty_calls | 199,725 | -0.14% | 3 | 33% | 231 |
| snake_viper_wild | 196,067 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 195,071 | -2.46% | 3 | 33% | 374 |
| snake_viper_tick | 191,418 | -4.29% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,104 | -14.95% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,334 (-4.83%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,212 | +1.67% |
| snake_abs_exit | +2,995 | +1.47% |
| unified | +2,430 | +1.09% |
| snake_abs_conv | +2,405 | +1.21% |
| snake_abs | +2,370 | +1.19% |
| benchmark_smallcap | +2,119 | +1.05% |
| snake_abs_exit_conv | +2,055 | +0.99% |
| snake_anaconda | +2,047 | +1.06% |
| intramonth | +2,047 | +0.97% |
| snake_viper_tick | +1,841 | +0.97% |
| benchmark | +1,476 | +0.66% |
| oracle | +1,471 | +0.69% |
| random_hold | +301 | +0.14% |
| intraweek | +266 | +0.13% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -526 | -0.31% |
| nifty_calls | -2,111 | -1.05% |

Average per day so far: unified Rs +602, benchmark Rs +579, intramonth Rs +307, oracle Rs +304, random_hold Rs +271, snake_abs_exit_conv Rs +215, intraweek Rs +190, snake_abs_exit Rs +182, benchmark_smallcap Rs +91, snake_abs Rs +51, snake_abs_conv Rs +48, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, nifty_calls Rs -6, snake_viper_wild Rs -112, snake_anaconda Rs -130, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -695

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.