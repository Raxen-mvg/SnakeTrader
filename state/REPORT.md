# Paper trading report

Updated 2026-12-11 13:22 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,193 | +13.10% | 0 | - | 237 |
| unified | 221,839 | +10.92% | 0 | - | 236 |
| oracle | 215,572 | +7.79% | 1 | 0% | 279 |
| intramonth | 212,963 | +6.48% | 0 | - | 235 |
| random_hold | 212,726 | +6.36% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,196 | +5.60% | 2 | 50% | 345 |
| intraweek | 207,646 | +3.82% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,643 | +3.82% | 3 | 67% | 414 |
| benchmark_smallcap | 203,721 | +1.86% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,415 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,241 | -0.38% | 1 | 100% | 255 |
| snake_anaconda | 192,642 | -3.68% | 3 | 33% | 374 |
| snake_viper_wild | 191,623 | -4.19% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 187,182 | -6.41% | 18 | 39% | 3,056 |
| gold | 170,071 | -14.96% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,532 (-5.73%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,581 | +1.36% |
| snake_viper_tick | +2,484 | +1.34% |
| benchmark | +1,186 | +0.53% |
| intraweek | +913 | +0.44% |
| random_hold | +175 | +0.08% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -120 | -0.06% |
| snake_abs_exit_conv | -481 | -0.23% |
| benchmark_smallcap | -908 | -0.44% |
| snake_abs | -1,025 | -0.51% |
| snake_abs_conv | -1,041 | -0.52% |
| snake_anaconda | -1,094 | -0.56% |
| oracle | -1,426 | -0.66% |
| gold | -3,304 | -1.91% |
| intramonth | -3,551 | -1.64% |
| unified | -4,109 | -1.82% |

Average per day so far: benchmark Rs +504, unified Rs +420, oracle Rs +299, intramonth Rs +249, random_hold Rs +245, snake_abs_exit Rs +228, snake_abs_exit_conv Rs +156, intraweek Rs +147, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -15, snake_anaconda Rs -157, snake_viper_wild Rs -190, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -313, gold Rs -576

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.