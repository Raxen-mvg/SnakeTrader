# Paper trading report

Updated 2026-12-01 14:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,492 | +13.25% | 0 | - | 236 |
| benchmark | 226,170 | +13.09% | 0 | - | 237 |
| intramonth | 213,510 | +6.75% | 0 | - | 235 |
| oracle | 211,844 | +5.92% | 0 | - | 233 |
| random_hold | 211,220 | +5.61% | 15 | 73% | 1,219 |
| intraweek | 208,185 | +4.09% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,521 | +3.76% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,975 | +3.49% | 3 | 67% | 385 |
| benchmark_smallcap | 204,461 | +2.23% | 0 | - | 237 |
| nifty_calls | 201,571 | +0.79% | 3 | 33% | 231 |
| snake_abs | 200,795 | +0.40% | 1 | 100% | 255 |
| snake_abs_conv | 200,592 | +0.30% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,654 | -0.67% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,985 | -3.01% | 16 | 44% | 2,768 |
| snake_anaconda | 192,197 | -3.90% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,493 | -15.75% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,400 (-5.30%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,522 | +1.73% |
| snake_viper_wild | +3,024 | +1.55% |
| snake_viper_tick | +2,992 | +1.57% |
| snake_abs | +1,948 | +0.98% |
| snake_abs_conv | +1,930 | +0.97% |
| snake_abs_exit_conv | +1,792 | +0.87% |
| benchmark_smallcap | +1,323 | +0.65% |
| snake_anaconda | +787 | +0.41% |
| random_hold | +681 | +0.32% |
| intraweek | +441 | +0.21% |
| unified | +325 | +0.14% |
| intramonth | +110 | +0.05% |
| gold | +99 | +0.06% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -360 | -0.16% |
| oracle | -752 | -0.35% |
| nifty_calls | -5,945 | -2.87% |

Average per day so far: unified Rs +602, benchmark Rs +595, intramonth Rs +307, oracle Rs +269, random_hold Rs +255, intraweek Rs +186, snake_abs_exit Rs +183, snake_abs_exit_conv Rs +170, benchmark_smallcap Rs +112, nifty_calls Rs +36, snake_abs Rs +19, snake_abs_conv Rs +14, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -37, snake_viper_tick Rs -182, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -716

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.