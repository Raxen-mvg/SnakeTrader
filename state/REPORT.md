# Paper trading report

Updated 2026-11-30 11:03 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,524 | +13.26% | 0 | - | 236 |
| benchmark | 225,336 | +12.67% | 0 | - | 237 |
| intramonth | 213,961 | +6.98% | 0 | - | 235 |
| oracle | 213,081 | +6.54% | 0 | - | 233 |
| random_hold | 210,841 | +5.42% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,148 | +4.07% | 2 | 50% | 345 |
| snake_abs_exit | 207,208 | +3.60% | 2 | 50% | 345 |
| intraweek | 207,073 | +3.54% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,228 | +1.61% | 0 | - | 237 |
| snake_abs | 201,624 | +0.81% | 1 | 100% | 255 |
| nifty_calls | 201,595 | +0.80% | 3 | 33% | 231 |
| snake_abs_conv | 201,466 | +0.73% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,056 | -0.97% | 17 | 47% | 2,973 |
| snake_anaconda | 194,737 | -2.63% | 3 | 33% | 374 |
| snake_viper_tick | 193,351 | -3.33% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,446 | -15.28% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,268 (-4.87%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +5,201 | +2.70% |
| snake_viper_tick | +3,773 | +1.99% |
| unified | +3,059 | +1.37% |
| snake_abs_exit | +2,915 | +1.43% |
| intramonth | +2,800 | +1.33% |
| snake_abs_conv | +1,953 | +0.98% |
| snake_abs | +1,920 | +0.96% |
| benchmark | +1,897 | +0.85% |
| benchmark_smallcap | +1,782 | +0.89% |
| snake_anaconda | +1,712 | +0.89% |
| snake_abs_exit_conv | +1,613 | +0.78% |
| oracle | +1,481 | +0.70% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -241 | -0.12% |
| random_hold | -524 | -0.25% |
| intraweek | -822 | -0.40% |
| gold | -1,184 | -0.69% |

Average per day so far: unified Rs +617, benchmark Rs +589, intramonth Rs +325, oracle Rs +304, random_hold Rs +252, snake_abs_exit_conv Rs +204, snake_abs_exit Rs +180, intraweek Rs +164, benchmark_smallcap Rs +83, snake_abs Rs +40, nifty_calls Rs +37, snake_abs_conv Rs +37, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -56, snake_anaconda Rs -139, snake_viper_tick Rs -208, snake_nonews Rs -270, snake Rs -289, gold Rs -711

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.