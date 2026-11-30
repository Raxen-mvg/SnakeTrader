# Paper trading report

Updated 2026-11-30 10:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,594 | +12.80% | 0 | - | 236 |
| benchmark | 225,122 | +12.56% | 0 | - | 237 |
| oracle | 213,031 | +6.51% | 0 | - | 233 |
| intramonth | 212,850 | +6.42% | 0 | - | 235 |
| random_hold | 211,500 | +5.75% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,987 | +4.49% | 2 | 50% | 345 |
| intraweek | 207,942 | +3.97% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,155 | +3.58% | 2 | 50% | 345 |
| benchmark_smallcap | 203,800 | +1.90% | 0 | - | 237 |
| snake_abs | 201,900 | +0.95% | 1 | 100% | 255 |
| snake_abs_conv | 201,743 | +0.87% | 1 | 100% | 255 |
| nifty_calls | 200,984 | +0.49% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,063 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 194,956 | -2.52% | 3 | 33% | 374 |
| snake_viper_tick | 191,414 | -4.29% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,989 | -15.01% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,210 (-4.90%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,208 | +1.66% |
| snake_abs_exit | +2,861 | +1.40% |
| snake_abs_exit_conv | +2,452 | +1.19% |
| benchmark_smallcap | +2,354 | +1.17% |
| snake_abs_conv | +2,230 | +1.12% |
| snake_abs | +2,196 | +1.10% |
| unified | +2,129 | +0.95% |
| snake_anaconda | +1,931 | +1.00% |
| snake_viper_tick | +1,836 | +0.97% |
| intramonth | +1,689 | +0.80% |
| benchmark | +1,683 | +0.75% |
| oracle | +1,431 | +0.68% |
| random_hold | +135 | +0.06% |
| intraweek | +46 | +0.02% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -641 | -0.38% |
| nifty_calls | -852 | -0.42% |

Average per day so far: unified Rs +595, benchmark Rs +584, oracle Rs +303, intramonth Rs +299, random_hold Rs +267, snake_abs_exit_conv Rs +225, intraweek Rs +185, snake_abs_exit Rs +179, benchmark_smallcap Rs +97, snake_abs Rs +46, snake_abs_conv Rs +44, nifty_calls Rs +23, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -112, snake_anaconda Rs -133, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -698

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.