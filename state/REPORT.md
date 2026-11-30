# Paper trading report

Updated 2026-11-30 09:21 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,264 | +12.63% | 0 | - | 236 |
| benchmark | 225,153 | +12.58% | 0 | - | 237 |
| oracle | 212,945 | +6.47% | 0 | - | 233 |
| random_hold | 212,900 | +6.45% | 13 | 69% | 1,037 |
| intramonth | 212,662 | +6.33% | 0 | - | 235 |
| intraweek | 209,188 | +4.59% | 40 | 55% | 4,400 |
| snake_abs_exit_conv | 206,792 | +3.40% | 2 | 50% | 345 |
| snake_abs_exit | 205,822 | +2.91% | 2 | 50% | 345 |
| benchmark_smallcap | 203,037 | +1.52% | 0 | - | 237 |
| nifty_calls | 201,836 | +0.92% | 3 | 33% | 202 |
| snake_abs | 200,187 | +0.09% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,987 | -0.01% | 1 | 100% | 255 |
| snake_viper_wild | 196,758 | -1.62% | 16 | 50% | 2,827 |
| snake_anaconda | 193,417 | -3.29% | 3 | 33% | 374 |
| snake_viper_tick | 193,412 | -3.29% | 15 | 47% | 2,625 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,857 | -15.07% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,140 (-4.93%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,903 | +2.02% |
| snake_viper_tick | +3,834 | +2.02% |
| unified | +1,798 | +0.81% |
| benchmark | +1,714 | +0.77% |
| benchmark_smallcap | +1,592 | +0.79% |
| random_hold | +1,534 | +0.73% |
| snake_abs_exit | +1,528 | +0.75% |
| intramonth | +1,501 | +0.71% |
| oracle | +1,345 | +0.64% |
| intraweek | +1,293 | +0.62% |
| snake_abs | +483 | +0.24% |
| snake_abs_conv | +474 | +0.24% |
| snake_anaconda | +393 | +0.20% |
| snake_abs_exit_conv | +257 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -773 | -0.45% |

Average per day so far: unified Rs +588, benchmark Rs +585, oracle Rs +301, random_hold Rs +300, intramonth Rs +294, intraweek Rs +214, snake_abs_exit_conv Rs +170, snake_abs_exit Rs +146, benchmark_smallcap Rs +78, nifty_calls Rs +43, snake_abs Rs +5, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -0, snake_viper_wild Rs -93, snake_anaconda Rs -173, snake_viper_tick Rs -206, snake_nonews Rs -270, snake Rs -289, gold Rs -701

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.