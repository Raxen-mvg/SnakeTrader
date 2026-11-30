# Paper trading report

Updated 2026-11-30 10:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,649 | +13.32% | 0 | - | 236 |
| benchmark | 225,314 | +12.66% | 0 | - | 237 |
| intramonth | 213,844 | +6.92% | 0 | - | 235 |
| oracle | 213,061 | +6.53% | 0 | - | 233 |
| random_hold | 211,667 | +5.83% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 209,780 | +4.89% | 2 | 50% | 345 |
| snake_abs_exit | 208,724 | +4.36% | 2 | 50% | 345 |
| intraweek | 208,421 | +4.21% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,463 | +1.73% | 0 | - | 237 |
| snake_abs | 202,923 | +1.46% | 1 | 100% | 255 |
| snake_abs_conv | 202,785 | +1.39% | 1 | 100% | 255 |
| nifty_calls | 201,732 | +0.87% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,260 | -1.37% | 17 | 47% | 2,973 |
| snake_anaconda | 195,808 | -2.10% | 3 | 33% | 374 |
| snake_viper_tick | 192,585 | -3.71% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,219 | -14.89% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,677 (-4.66%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,430 | +2.17% |
| snake_viper_wild | +4,405 | +2.28% |
| snake_abs_conv | +3,272 | +1.64% |
| snake_abs_exit_conv | +3,245 | +1.57% |
| snake_abs | +3,219 | +1.61% |
| unified | +3,183 | +1.43% |
| snake_viper_tick | +3,008 | +1.59% |
| snake_anaconda | +2,783 | +1.44% |
| intramonth | +2,683 | +1.27% |
| benchmark_smallcap | +2,018 | +1.00% |
| benchmark | +1,874 | +0.84% |
| oracle | +1,461 | +0.69% |
| intraweek | +525 | +0.25% |
| random_hold | +301 | +0.14% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -104 | -0.05% |
| gold | -411 | -0.24% |

Average per day so far: unified Rs +620, benchmark Rs +589, intramonth Rs +322, oracle Rs +304, random_hold Rs +271, snake_abs_exit_conv Rs +245, snake_abs_exit Rs +218, intraweek Rs +196, benchmark_smallcap Rs +89, snake_abs Rs +71, snake_abs_conv Rs +70, nifty_calls Rs +40, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -78, snake_anaconda Rs -110, snake_viper_tick Rs -232, snake_nonews Rs -270, snake Rs -289, gold Rs -693

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.