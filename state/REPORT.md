# Paper trading report

Updated 2026-11-30 10:42 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,489 | +13.24% | 0 | - | 236 |
| benchmark | 225,291 | +12.64% | 0 | - | 237 |
| intramonth | 214,060 | +7.03% | 0 | - | 235 |
| oracle | 212,770 | +6.38% | 0 | - | 233 |
| random_hold | 210,717 | +5.36% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,615 | +4.81% | 2 | 50% | 345 |
| snake_abs_exit | 208,536 | +4.27% | 2 | 50% | 345 |
| intraweek | 206,946 | +3.47% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| snake_abs | 202,809 | +1.41% | 1 | 100% | 255 |
| snake_abs_conv | 202,660 | +1.33% | 1 | 100% | 255 |
| nifty_calls | 201,468 | +0.73% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,133 | -1.43% | 17 | 47% | 2,973 |
| snake_anaconda | 195,583 | -2.21% | 3 | 33% | 374 |
| snake_viper_tick | 192,473 | -3.76% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,055 | -14.97% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,348 (-4.83%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,278 | +2.22% |
| snake_abs_exit | +4,243 | +2.08% |
| snake_abs_conv | +3,147 | +1.58% |
| snake_abs | +3,105 | +1.55% |
| snake_abs_exit_conv | +3,080 | +1.49% |
| unified | +3,023 | +1.35% |
| intramonth | +2,899 | +1.37% |
| snake_viper_tick | +2,895 | +1.53% |
| snake_anaconda | +2,559 | +1.32% |
| benchmark | +1,851 | +0.83% |
| benchmark_smallcap | +1,816 | +0.90% |
| oracle | +1,170 | +0.55% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -368 | -0.18% |
| gold | -575 | -0.34% |
| random_hold | -649 | -0.31% |
| intraweek | -949 | -0.46% |

Average per day so far: unified Rs +616, benchmark Rs +588, intramonth Rs +327, oracle Rs +297, random_hold Rs +249, snake_abs_exit_conv Rs +240, snake_abs_exit Rs +213, intraweek Rs +162, benchmark_smallcap Rs +84, snake_abs Rs +69, snake_abs_conv Rs +67, nifty_calls Rs +34, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -82, snake_anaconda Rs -116, snake_viper_tick Rs -235, snake_nonews Rs -270, snake Rs -289, gold Rs -696

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.