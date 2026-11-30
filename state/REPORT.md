# Paper trading report

Updated 2026-11-30 12:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,971 | +12.99% | 0 | - | 237 |
| unified | 225,527 | +12.76% | 0 | - | 236 |
| intramonth | 212,796 | +6.40% | 0 | - | 235 |
| oracle | 212,691 | +6.34% | 0 | - | 233 |
| random_hold | 210,575 | +5.29% | 14 | 71% | 1,093 |
| intraweek | 207,239 | +3.62% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,532 | +2.77% | 2 | 50% | 345 |
| nifty_calls | 205,117 | +2.56% | 3 | 33% | 231 |
| snake_abs_exit | 204,822 | +2.41% | 2 | 50% | 345 |
| benchmark_smallcap | 203,217 | +1.61% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,427 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,247 | -0.38% | 1 | 100% | 255 |
| snake_viper_wild | 197,353 | -1.32% | 17 | 47% | 2,973 |
| snake_viper_tick | 192,666 | -3.67% | 16 | 44% | 2,768 |
| snake_anaconda | 192,538 | -3.73% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,430 | -15.29% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,564 (-5.22%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,498 | +2.33% |
| nifty_calls | +3,281 | +1.62% |
| snake_viper_tick | +3,089 | +1.63% |
| benchmark | +2,532 | +1.13% |
| unified | +2,061 | +0.92% |
| benchmark_smallcap | +1,771 | +0.88% |
| intramonth | +1,634 | +0.77% |
| oracle | +1,091 | +0.52% |
| snake_abs_exit | +528 | +0.26% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -266 | -0.13% |
| snake_abs | -277 | -0.14% |
| snake_anaconda | -486 | -0.25% |
| intraweek | -656 | -0.32% |
| random_hold | -791 | -0.37% |
| snake_abs_exit_conv | -1,003 | -0.49% |
| gold | -1,200 | -0.70% |

Average per day so far: benchmark Rs +604, unified Rs +594, intramonth Rs +298, oracle Rs +295, random_hold Rs +246, intraweek Rs +168, snake_abs_exit_conv Rs +138, snake_abs_exit Rs +121, nifty_calls Rs +119, benchmark_smallcap Rs +82, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -14, snake_abs_conv Rs -19, snake_viper_wild Rs -76, snake_anaconda Rs -196, snake_viper_tick Rs -229, snake_nonews Rs -270, snake Rs -289, gold Rs -711

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.