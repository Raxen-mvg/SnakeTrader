# Paper trading report

Updated 2026-12-07 11:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,237 | +14.12% | 0 | - | 236 |
| benchmark | 224,969 | +12.48% | 0 | - | 237 |
| intramonth | 216,584 | +8.29% | 0 | - | 235 |
| oracle | 216,282 | +8.14% | 0 | - | 233 |
| random_hold | 213,126 | +6.56% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,053 | +5.03% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,773 | +3.89% | 3 | 67% | 414 |
| intraweek | 207,504 | +3.75% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,024 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,865 | -0.57% | 1 | 100% | 255 |
| snake_abs_conv | 198,683 | -0.66% | 1 | 100% | 255 |
| snake_viper_wild | 196,011 | -1.99% | 19 | 42% | 3,269 |
| snake_anaconda | 191,956 | -4.02% | 3 | 33% | 374 |
| snake_viper_tick | 191,495 | -4.25% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,458 | -13.27% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,854 (-4.57%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,833 | +2.87% |
| oracle | +3,027 | +1.42% |
| random_hold | +2,158 | +1.02% |
| unified | +1,070 | +0.47% |
| intramonth | +497 | +0.23% |
| benchmark_smallcap | +235 | +0.12% |
| benchmark | +46 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -178 | -0.09% |
| snake_anaconda | -1,680 | -0.87% |
| snake_viper_tick | -2,155 | -1.11% |
| snake_viper_wild | -2,227 | -1.12% |
| snake_abs_conv | -2,721 | -1.35% |
| snake_abs | -2,728 | -1.35% |
| snake_abs_exit | -2,760 | -1.30% |
| snake_abs_exit_conv | -2,847 | -1.35% |

Average per day so far: unified Rs +588, benchmark Rs +520, intramonth Rs +346, oracle Rs +339, random_hold Rs +273, snake_abs_exit Rs +223, snake_abs_exit_conv Rs +173, intraweek Rs +156, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -25, snake_abs_conv Rs -29, snake_viper_wild Rs -100, snake_anaconda Rs -187, nifty_calls Rs -220, snake_viper_tick Rs -230, snake_nonews Rs -241, snake Rs -258, gold Rs -553

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.