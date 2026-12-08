# Paper trading report

Updated 2026-12-08 13:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,859 | +14.43% | 0 | - | 236 |
| benchmark | 227,188 | +13.59% | 0 | - | 237 |
| oracle | 217,773 | +8.89% | 0 | - | 233 |
| intramonth | 217,524 | +8.76% | 0 | - | 235 |
| random_hold | 212,231 | +6.12% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,679 | +5.34% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,302 | +3.65% | 3 | 67% | 414 |
| intraweek | 206,883 | +3.44% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,492 | +2.75% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,065 | -0.97% | 1 | 100% | 255 |
| snake_viper_wild | 198,009 | -0.99% | 19 | 42% | 3,269 |
| snake_abs_conv | 197,862 | -1.07% | 1 | 100% | 255 |
| snake_viper_tick | 193,373 | -3.31% | 18 | 39% | 3,056 |
| snake_anaconda | 191,581 | -4.21% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,754 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,495 (-4.25%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,403 | +0.71% |
| benchmark | +1,377 | +0.61% |
| snake_viper_tick | +1,311 | +0.68% |
| benchmark_smallcap | +975 | +0.48% |
| oracle | +520 | +0.24% |
| intramonth | +394 | +0.18% |
| unified | +252 | +0.11% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -87 | -0.04% |
| intraweek | -667 | -0.32% |
| snake_anaconda | -668 | -0.35% |
| random_hold | -682 | -0.32% |
| gold | -690 | -0.40% |
| snake_abs | -939 | -0.47% |
| snake_abs_conv | -951 | -0.48% |
| snake_abs_exit_conv | -1,093 | -0.53% |

Average per day so far: unified Rs +589, benchmark Rs +555, oracle Rs +363, intramonth Rs +358, random_hold Rs +250, snake_abs_exit Rs +232, snake_abs_exit_conv Rs +159, intraweek Rs +140, benchmark_smallcap Rs +122, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -41, snake_abs_conv Rs -46, snake_viper_wild Rs -49, snake_viper_tick Rs -174, snake_anaconda Rs -191, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -536

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.