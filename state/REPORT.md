# Paper trading report

Updated 2026-12-01 11:14 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,318 | +13.16% | 0 | - | 236 |
| benchmark | 226,063 | +13.03% | 0 | - | 237 |
| intramonth | 213,526 | +6.76% | 0 | - | 235 |
| oracle | 212,608 | +6.30% | 0 | - | 233 |
| random_hold | 211,001 | +5.50% | 15 | 73% | 1,219 |
| intraweek | 208,012 | +4.01% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,761 | +3.38% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,709 | +3.35% | 3 | 67% | 385 |
| benchmark_smallcap | 204,640 | +2.32% | 0 | - | 237 |
| nifty_calls | 202,183 | +1.09% | 3 | 33% | 231 |
| snake_abs | 200,460 | +0.23% | 1 | 100% | 255 |
| snake_abs_conv | 200,266 | +0.13% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,509 | -0.74% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,845 | -3.08% | 16 | 44% | 2,768 |
| snake_anaconda | 192,217 | -3.89% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,980 | -16.51% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,509 (-5.25%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,879 | +1.47% |
| snake_viper_tick | +2,852 | +1.49% |
| snake_abs_exit | +2,762 | +1.35% |
| snake_abs | +1,613 | +0.81% |
| snake_abs_conv | +1,603 | +0.81% |
| snake_abs_exit_conv | +1,527 | +0.74% |
| benchmark_smallcap | +1,502 | +0.74% |
| snake_anaconda | +807 | +0.42% |
| random_hold | +462 | +0.22% |
| intraweek | +269 | +0.13% |
| unified | +152 | +0.07% |
| intramonth | +126 | +0.06% |
| oracle | +11 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -467 | -0.21% |
| gold | -1,414 | -0.84% |
| nifty_calls | -5,333 | -2.57% |

Average per day so far: unified Rs +598, benchmark Rs +592, intramonth Rs +307, oracle Rs +287, random_hold Rs +250, intraweek Rs +182, snake_abs_exit Rs +165, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +116, nifty_calls Rs +50, snake_abs Rs +11, snake_abs_conv Rs +6, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -41, snake_viper_tick Rs -187, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.