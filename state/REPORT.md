# Paper trading report

Updated 2026-12-11 14:16 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,637 | +13.32% | 0 | - | 237 |
| unified | 222,221 | +11.11% | 0 | - | 236 |
| oracle | 216,271 | +8.14% | 1 | 0% | 279 |
| random_hold | 212,932 | +6.47% | 16 | 69% | 1,247 |
| intramonth | 212,844 | +6.42% | 0 | - | 235 |
| snake_abs_exit | 211,126 | +5.56% | 2 | 50% | 345 |
| intraweek | 207,928 | +3.96% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,211 | +3.60% | 3 | 67% | 414 |
| benchmark_smallcap | 204,237 | +2.12% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,584 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,407 | -0.30% | 1 | 100% | 255 |
| snake_anaconda | 193,076 | -3.46% | 3 | 33% | 374 |
| snake_viper_wild | 189,656 | -5.17% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,264 | -7.37% | 18 | 39% | 3,056 |
| gold | 170,745 | -14.63% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,802 (-5.60%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,629 | +0.72% |
| intraweek | +1,195 | +0.58% |
| snake_viper_wild | +615 | +0.33% |
| snake_viper_tick | +566 | +0.31% |
| random_hold | +381 | +0.18% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -191 | -0.09% |
| benchmark_smallcap | -392 | -0.19% |
| snake_anaconda | -659 | -0.34% |
| oracle | -726 | -0.34% |
| snake_abs | -856 | -0.43% |
| snake_abs_conv | -874 | -0.44% |
| snake_abs_exit_conv | -913 | -0.44% |
| gold | -2,630 | -1.52% |
| intramonth | -3,669 | -1.70% |
| unified | -3,727 | -1.65% |

Average per day so far: benchmark Rs +512, unified Rs +427, oracle Rs +313, random_hold Rs +249, intramonth Rs +247, snake_abs_exit Rs +227, intraweek Rs +152, snake_abs_exit_conv Rs +147, benchmark_smallcap Rs +88, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -8, snake_abs_conv Rs -12, snake_anaconda Rs -147, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -235, snake Rs -238, snake_viper_tick Rs -359, gold Rs -563

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.