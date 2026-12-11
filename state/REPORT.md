# Paper trading report

Updated 2026-12-11 13:25 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,101 | +13.05% | 0 | - | 237 |
| unified | 221,923 | +10.96% | 0 | - | 236 |
| oracle | 215,885 | +7.94% | 1 | 0% | 279 |
| intramonth | 213,002 | +6.50% | 0 | - | 235 |
| random_hold | 212,869 | +6.43% | 16 | 69% | 1,247 |
| snake_abs_exit | 211,084 | +5.54% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,975 | +3.99% | 3 | 67% | 414 |
| intraweek | 207,830 | +3.92% | 50 | 52% | 5,474 |
| benchmark_smallcap | 203,755 | +1.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,346 | -0.33% | 1 | 100% | 255 |
| snake_abs_conv | 199,170 | -0.41% | 1 | 100% | 255 |
| snake_anaconda | 192,776 | -3.61% | 3 | 33% | 374 |
| snake_viper_wild | 192,724 | -3.64% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake_viper_tick | 188,269 | -5.87% | 18 | 39% | 3,056 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,989 | -15.01% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,637 (-5.68%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,682 | +1.95% |
| snake_viper_tick | +3,571 | +1.93% |
| intraweek | +1,097 | +0.53% |
| benchmark | +1,094 | +0.49% |
| random_hold | +318 | +0.15% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit_conv | -149 | -0.07% |
| snake_abs_exit | -233 | -0.11% |
| benchmark_smallcap | -874 | -0.43% |
| snake_anaconda | -959 | -0.49% |
| snake_abs | -1,094 | -0.55% |
| snake_abs_conv | -1,111 | -0.56% |
| oracle | -1,112 | -0.51% |
| gold | -3,387 | -1.95% |
| intramonth | -3,512 | -1.62% |
| unified | -4,024 | -1.78% |

Average per day so far: benchmark Rs +502, unified Rs +422, oracle Rs +305, intramonth Rs +250, random_hold Rs +247, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +163, intraweek Rs +151, benchmark_smallcap Rs +78, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -13, snake_abs_conv Rs -17, snake_anaconda Rs -154, snake_viper_wild Rs -165, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -286, gold Rs -577

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.