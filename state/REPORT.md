# Paper trading report

Updated 2026-12-11 15:10 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,461 | +13.23% | 0 | - | 237 |
| unified | 222,994 | +11.50% | 0 | - | 236 |
| oracle | 215,743 | +7.87% | 1 | 0% | 279 |
| intramonth | 212,938 | +6.47% | 0 | - | 235 |
| random_hold | 212,817 | +6.41% | 16 | 69% | 1,247 |
| snake_abs_exit | 210,294 | +5.15% | 2 | 50% | 345 |
| intraweek | 207,822 | +3.91% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 206,505 | +3.25% | 3 | 67% | 414 |
| benchmark_smallcap | 203,979 | +1.99% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,224 | -0.89% | 1 | 100% | 255 |
| snake_abs_conv | 198,062 | -0.97% | 1 | 100% | 255 |
| snake_anaconda | 192,172 | -3.91% | 3 | 33% | 374 |
| snake_viper_wild | 189,657 | -5.17% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 185,270 | -7.37% | 18 | 39% | 3,056 |
| gold | 171,288 | -14.36% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,832 (-5.58%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,454 | +0.65% |
| intraweek | +1,089 | +0.53% |
| snake_viper_wild | +616 | +0.33% |
| snake_viper_tick | +572 | +0.31% |
| random_hold | +266 | +0.12% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -650 | -0.32% |
| snake_abs_exit | -1,023 | -0.48% |
| oracle | -1,255 | -0.58% |
| snake_anaconda | -1,563 | -0.81% |
| snake_abs_exit_conv | -1,619 | -0.78% |
| gold | -2,088 | -1.20% |
| snake_abs | -2,216 | -1.11% |
| snake_abs_conv | -2,219 | -1.11% |
| unified | -2,954 | -1.31% |
| intramonth | -3,576 | -1.65% |

Average per day so far: benchmark Rs +509, unified Rs +442, oracle Rs +303, intramonth Rs +249, random_hold Rs +246, snake_abs_exit Rs +210, intraweek Rs +150, snake_abs_exit_conv Rs +133, benchmark_smallcap Rs +83, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -36, snake_abs_conv Rs -40, snake_anaconda Rs -167, nifty_calls Rs -203, snake_nonews Rs -222, snake_viper_wild Rs -235, snake Rs -238, snake_viper_tick Rs -359, gold Rs -552

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.