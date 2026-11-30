# Paper trading report

Updated 2026-11-30 09:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,969 | +12.98% | 0 | - | 236 |
| benchmark | 225,122 | +12.56% | 0 | - | 237 |
| oracle | 213,716 | +6.86% | 0 | - | 233 |
| intramonth | 213,178 | +6.59% | 0 | - | 235 |
| random_hold | 211,858 | +5.93% | 13 | 69% | 1,037 |
| intraweek | 209,470 | +4.74% | 40 | 55% | 4,400 |
| snake_abs_exit_conv | 207,871 | +3.94% | 2 | 50% | 345 |
| snake_abs_exit | 207,193 | +3.60% | 2 | 50% | 345 |
| benchmark_smallcap | 203,374 | +1.69% | 0 | - | 237 |
| nifty_calls | 201,836 | +0.92% | 3 | 33% | 202 |
| snake_abs | 201,281 | +0.64% | 1 | 100% | 255 |
| snake_abs_conv | 201,105 | +0.55% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,888 | -1.56% | 16 | 50% | 2,827 |
| snake_anaconda | 194,990 | -2.50% | 3 | 33% | 374 |
| snake_viper_tick | 193,539 | -3.23% | 15 | 47% | 2,625 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,709 | -15.14% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,496 (-4.75%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,033 | +2.09% |
| snake_viper_tick | +3,961 | +2.09% |
| snake_abs_exit | +2,899 | +1.42% |
| unified | +2,503 | +1.12% |
| oracle | +2,116 | +1.00% |
| intramonth | +2,016 | +0.95% |
| snake_anaconda | +1,966 | +1.02% |
| benchmark_smallcap | +1,928 | +0.96% |
| benchmark | +1,683 | +0.75% |
| snake_abs_conv | +1,592 | +0.80% |
| snake_abs | +1,577 | +0.79% |
| intraweek | +1,574 | +0.76% |
| snake_abs_exit_conv | +1,336 | +0.65% |
| random_hold | +492 | +0.23% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -921 | -0.54% |

Average per day so far: unified Rs +604, benchmark Rs +584, oracle Rs +319, intramonth Rs +306, random_hold Rs +276, intraweek Rs +220, snake_abs_exit_conv Rs +197, snake_abs_exit Rs +180, benchmark_smallcap Rs +87, nifty_calls Rs +43, snake_abs Rs +31, snake_abs_conv Rs +28, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -89, snake_anaconda Rs -132, snake_viper_tick Rs -202, snake_nonews Rs -270, snake Rs -289, gold Rs -704

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.