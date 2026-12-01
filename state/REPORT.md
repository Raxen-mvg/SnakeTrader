# Paper trading report

Updated 2026-12-01 11:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,986 | +12.99% | 0 | - | 236 |
| benchmark | 225,734 | +12.87% | 0 | - | 237 |
| intramonth | 212,889 | +6.44% | 0 | - | 235 |
| oracle | 212,505 | +6.25% | 0 | - | 233 |
| random_hold | 211,085 | +5.54% | 15 | 73% | 1,219 |
| intraweek | 208,146 | +4.07% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,936 | +3.97% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,218 | +3.61% | 3 | 67% | 385 |
| benchmark_smallcap | 204,349 | +2.17% | 0 | - | 237 |
| nifty_calls | 200,779 | +0.39% | 3 | 33% | 231 |
| snake_abs | 200,518 | +0.26% | 1 | 100% | 255 |
| snake_abs_conv | 200,325 | +0.16% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,620 | -0.19% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,918 | -2.54% | 16 | 44% | 2,768 |
| snake_anaconda | 192,429 | -3.79% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,997 | -16.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,239 (-5.38%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,990 | +2.04% |
| snake_abs_exit | +3,938 | +1.93% |
| snake_viper_tick | +3,925 | +2.06% |
| snake_abs_exit_conv | +2,035 | +0.99% |
| snake_abs | +1,670 | +0.84% |
| snake_abs_conv | +1,662 | +0.84% |
| benchmark_smallcap | +1,211 | +0.60% |
| snake_anaconda | +1,019 | +0.53% |
| random_hold | +546 | +0.26% |
| intraweek | +402 | +0.19% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| oracle | -91 | -0.04% |
| unified | -180 | -0.08% |
| intramonth | -511 | -0.24% |
| benchmark | -796 | -0.35% |
| gold | -1,397 | -0.83% |
| nifty_calls | -6,737 | -3.25% |

Average per day so far: unified Rs +591, benchmark Rs +585, intramonth Rs +293, oracle Rs +284, random_hold Rs +252, snake_abs_exit Rs +194, intraweek Rs +185, snake_abs_exit_conv Rs +176, benchmark_smallcap Rs +109, nifty_calls Rs +18, snake_abs Rs +12, snake_abs_conv Rs +8, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -11, snake_viper_tick Rs -154, snake_anaconda Rs -194, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.