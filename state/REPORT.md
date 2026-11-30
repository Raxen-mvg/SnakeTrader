# Paper trading report

Updated 2026-11-30 09:24 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,421 | +12.71% | 0 | - | 236 |
| benchmark | 225,046 | +12.52% | 0 | - | 237 |
| oracle | 213,378 | +6.69% | 0 | - | 233 |
| random_hold | 212,924 | +6.46% | 13 | 69% | 1,037 |
| intramonth | 212,770 | +6.38% | 0 | - | 235 |
| intraweek | 209,147 | +4.57% | 40 | 55% | 4,400 |
| snake_abs_exit_conv | 206,955 | +3.48% | 2 | 50% | 345 |
| snake_abs_exit | 206,269 | +3.13% | 2 | 50% | 345 |
| benchmark_smallcap | 203,217 | +1.61% | 0 | - | 237 |
| nifty_calls | 201,836 | +0.92% | 3 | 33% | 202 |
| snake_abs | 200,334 | +0.17% | 1 | 100% | 255 |
| snake_abs_conv | 200,135 | +0.07% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 196,677 | -1.66% | 16 | 50% | 2,827 |
| snake_anaconda | 193,828 | -3.09% | 3 | 33% | 374 |
| snake_viper_tick | 193,332 | -3.33% | 15 | 47% | 2,625 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,874 | -15.06% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,302 (-4.85%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,822 | +1.98% |
| snake_viper_tick | +3,754 | +1.98% |
| snake_abs_exit | +1,975 | +0.97% |
| unified | +1,956 | +0.88% |
| oracle | +1,778 | +0.84% |
| benchmark_smallcap | +1,771 | +0.88% |
| intramonth | +1,608 | +0.76% |
| benchmark | +1,606 | +0.72% |
| random_hold | +1,558 | +0.74% |
| intraweek | +1,251 | +0.60% |
| snake_anaconda | +804 | +0.42% |
| snake_abs | +630 | +0.32% |
| snake_abs_conv | +621 | +0.31% |
| snake_abs_exit_conv | +420 | +0.20% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -756 | -0.44% |

Average per day so far: unified Rs +591, benchmark Rs +582, oracle Rs +311, random_hold Rs +301, intramonth Rs +297, intraweek Rs +213, snake_abs_exit_conv Rs +174, snake_abs_exit Rs +157, benchmark_smallcap Rs +82, nifty_calls Rs +43, snake_abs Rs +8, snake_abs_conv Rs +3, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -95, snake_anaconda Rs -162, snake_viper_tick Rs -208, snake_nonews Rs -270, snake Rs -289, gold Rs -701

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.