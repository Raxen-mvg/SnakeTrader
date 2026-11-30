# Paper trading report

Updated 2026-11-30 11:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,203 | +13.10% | 0 | - | 236 |
| benchmark | 225,428 | +12.71% | 0 | - | 237 |
| intramonth | 213,523 | +6.76% | 0 | - | 235 |
| oracle | 212,265 | +6.13% | 0 | - | 233 |
| random_hold | 210,464 | +5.23% | 14 | 71% | 1,093 |
| intraweek | 206,780 | +3.39% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,179 | +3.09% | 2 | 50% | 345 |
| snake_abs_exit | 205,614 | +2.81% | 2 | 50% | 345 |
| benchmark_smallcap | 203,284 | +1.64% | 0 | - | 237 |
| nifty_calls | 202,384 | +1.19% | 3 | 33% | 231 |
| snake_abs | 200,145 | +0.07% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,967 | -0.02% | 1 | 100% | 255 |
| snake_viper_wild | 196,024 | -1.99% | 17 | 47% | 2,973 |
| snake_anaconda | 192,899 | -3.55% | 3 | 33% | 374 |
| snake_viper_tick | 191,387 | -4.31% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,660 | -15.17% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,736 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,169 | +1.64% |
| unified | +2,738 | +1.23% |
| intramonth | +2,361 | +1.12% |
| benchmark | +1,989 | +0.89% |
| benchmark_smallcap | +1,838 | +0.91% |
| snake_viper_tick | +1,809 | +0.95% |
| snake_abs_exit | +1,321 | +0.65% |
| oracle | +665 | +0.31% |
| nifty_calls | +548 | +0.27% |
| snake_abs_conv | +453 | +0.23% |
| snake_abs | +441 | +0.22% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_anaconda | -125 | -0.07% |
| snake_abs_exit_conv | -356 | -0.17% |
| random_hold | -902 | -0.43% |
| gold | -970 | -0.57% |
| intraweek | -1,116 | -0.54% |

Average per day so far: unified Rs +609, benchmark Rs +591, intramonth Rs +314, oracle Rs +285, random_hold Rs +243, intraweek Rs +158, snake_abs_exit_conv Rs +154, snake_abs_exit Rs +140, benchmark_smallcap Rs +84, nifty_calls Rs +55, snake_abs Rs +4, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -1, snake_viper_wild Rs -114, snake_anaconda Rs -187, snake_viper_tick Rs -269, snake_nonews Rs -270, snake Rs -289, gold Rs -706

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.