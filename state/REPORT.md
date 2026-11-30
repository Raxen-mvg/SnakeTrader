# Paper trading report

Updated 2026-11-30 09:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,936 | +12.97% | 0 | - | 236 |
| benchmark | 225,115 | +12.56% | 0 | - | 237 |
| intramonth | 213,262 | +6.63% | 0 | - | 235 |
| oracle | 213,160 | +6.58% | 0 | - | 233 |
| random_hold | 211,548 | +5.77% | 14 | 71% | 1,093 |
| intraweek | 208,183 | +4.09% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 208,004 | +4.00% | 2 | 50% | 345 |
| snake_abs_exit | 207,003 | +3.50% | 2 | 50% | 345 |
| benchmark_smallcap | 203,822 | +1.91% | 0 | - | 237 |
| snake_abs | 201,454 | +0.73% | 1 | 100% | 255 |
| snake_abs_conv | 201,295 | +0.65% | 1 | 100% | 255 |
| nifty_calls | 200,857 | +0.43% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,498 | -2.25% | 17 | 47% | 2,973 |
| snake_anaconda | 194,686 | -2.66% | 3 | 33% | 374 |
| snake_viper_tick | 190,871 | -4.56% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,907 | -15.05% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,309 (-4.85%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +2,709 | +1.33% |
| snake_viper_wild | +2,643 | +1.37% |
| unified | +2,470 | +1.11% |
| benchmark_smallcap | +2,377 | +1.18% |
| intramonth | +2,101 | +0.99% |
| snake_abs_conv | +1,782 | +0.89% |
| snake_abs | +1,751 | +0.88% |
| benchmark | +1,675 | +0.75% |
| snake_anaconda | +1,661 | +0.86% |
| oracle | +1,560 | +0.74% |
| snake_abs_exit_conv | +1,469 | +0.71% |
| snake_viper_tick | +1,293 | +0.68% |
| intraweek | +288 | +0.14% |
| random_hold | +182 | +0.09% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -723 | -0.42% |
| nifty_calls | -979 | -0.48% |

Average per day so far: unified Rs +603, benchmark Rs +584, intramonth Rs +308, oracle Rs +306, random_hold Rs +269, snake_abs_exit_conv Rs +200, intraweek Rs +190, snake_abs_exit Rs +175, benchmark_smallcap Rs +98, snake_abs Rs +35, snake_abs_conv Rs +32, nifty_calls Rs +20, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -129, snake_anaconda Rs -140, snake_nonews Rs -270, snake_viper_tick Rs -285, snake Rs -289, gold Rs -700

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.