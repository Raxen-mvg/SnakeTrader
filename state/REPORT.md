# Paper trading report

Updated 2026-12-08 15:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,374 | +14.19% | 0 | - | 236 |
| benchmark | 226,713 | +13.36% | 0 | - | 237 |
| oracle | 217,286 | +8.64% | 1 | 0% | 279 |
| intramonth | 217,177 | +8.59% | 0 | - | 235 |
| random_hold | 212,382 | +6.19% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,998 | +5.50% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,849 | +3.92% | 3 | 67% | 414 |
| intraweek | 206,636 | +3.32% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,876 | +2.44% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,585 | -0.71% | 1 | 100% | 255 |
| snake_abs_conv | 198,394 | -0.80% | 1 | 100% | 255 |
| snake_viper_wild | 196,915 | -1.54% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,324 | -3.84% | 18 | 39% | 3,056 |
| snake_anaconda | 192,303 | -3.85% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,803 | -13.10% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,179 (-4.41%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +903 | +0.40% |
| benchmark_smallcap | +359 | +0.17% |
| snake_viper_wild | +308 | +0.16% |
| snake_viper_tick | +261 | +0.14% |
| snake_abs_exit | +233 | +0.11% |
| snake_anaconda | +54 | +0.03% |
| intramonth | +48 | +0.02% |
| oracle | +32 | +0.01% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -233 | -0.10% |
| snake_abs_conv | -419 | -0.21% |
| snake_abs | -420 | -0.21% |
| random_hold | -531 | -0.25% |
| snake_abs_exit_conv | -546 | -0.26% |
| gold | -641 | -0.37% |
| intraweek | -915 | -0.44% |

Average per day so far: unified Rs +579, benchmark Rs +545, oracle Rs +353, intramonth Rs +351, random_hold Rs +253, snake_abs_exit Rs +239, snake_abs_exit_conv Rs +171, intraweek Rs +135, benchmark_smallcap Rs +108, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -35, snake_viper_wild Rs -75, snake_anaconda Rs -175, snake_viper_tick Rs -202, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.