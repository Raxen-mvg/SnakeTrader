# Paper trading report

Updated 2026-12-11 14:28 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,583 | +13.29% | 0 | - | 237 |
| unified | 221,872 | +10.94% | 0 | - | 236 |
| oracle | 215,873 | +7.94% | 1 | 0% | 279 |
| random_hold | 212,799 | +6.40% | 16 | 69% | 1,247 |
| intramonth | 212,543 | +6.27% | 0 | - | 235 |
| snake_abs_exit | 211,079 | +5.54% | 2 | 50% | 345 |
| intraweek | 207,828 | +3.91% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,472 | +3.74% | 3 | 67% | 414 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,421 | -0.29% | 1 | 100% | 255 |
| snake_abs_conv | 199,248 | -0.38% | 1 | 100% | 255 |
| snake_anaconda | 192,873 | -3.56% | 3 | 33% | 374 |
| snake_viper_wild | 190,671 | -4.66% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,260 | -6.87% | 18 | 39% | 3,056 |
| gold | 170,794 | -14.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,571 (-5.71%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,629 | +0.86% |
| benchmark | +1,576 | +0.70% |
| snake_viper_tick | +1,563 | +0.85% |
| intraweek | +1,094 | +0.53% |
| random_hold | +248 | +0.12% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -238 | -0.11% |
| benchmark_smallcap | -482 | -0.24% |
| snake_abs_exit_conv | -652 | -0.31% |
| snake_anaconda | -863 | -0.45% |
| snake_abs | -1,019 | -0.51% |
| snake_abs_conv | -1,034 | -0.52% |
| oracle | -1,124 | -0.52% |
| gold | -2,581 | -1.49% |
| intramonth | -3,971 | -1.83% |
| unified | -4,076 | -1.80% |

Average per day so far: benchmark Rs +511, unified Rs +421, oracle Rs +305, random_hold Rs +246, intramonth Rs +241, snake_abs_exit Rs +226, snake_abs_exit_conv Rs +152, intraweek Rs +151, benchmark_smallcap Rs +86, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -12, snake_abs_conv Rs -15, snake_anaconda Rs -152, nifty_calls Rs -203, snake_viper_wild Rs -212, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -335, gold Rs -562

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.