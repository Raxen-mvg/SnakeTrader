# Paper trading report

Updated 2026-12-09 12:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,572 | +14.29% | 0 | - | 236 |
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| intramonth | 217,436 | +8.72% | 0 | - | 235 |
| oracle | 216,299 | +8.15% | 1 | 0% | 279 |
| random_hold | 213,238 | +6.62% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,436 | +5.72% | 2 | 50% | 345 |
| intraweek | 208,329 | +4.16% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,701 | +3.85% | 3 | 67% | 414 |
| benchmark_smallcap | 205,761 | +2.88% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,735 | -0.63% | 1 | 100% | 255 |
| snake_abs_conv | 198,546 | -0.73% | 1 | 100% | 255 |
| snake_viper_wild | 194,613 | -2.69% | 19 | 42% | 3,269 |
| snake_anaconda | 191,784 | -4.11% | 3 | 33% | 374 |
| snake_viper_tick | 190,072 | -4.96% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,521 | -13.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,341 (-4.33%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,192 | +0.57% |
| benchmark_smallcap | +874 | +0.43% |
| random_hold | +676 | +0.32% |
| snake_abs_exit | +406 | +0.19% |
| snake_abs_conv | +177 | +0.09% |
| snake_abs | +175 | +0.09% |
| snake_abs_exit_conv | +49 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -100 | -0.05% |
| benchmark | -222 | -0.10% |
| unified | -228 | -0.10% |
| snake_anaconda | -499 | -0.26% |
| gold | -1,167 | -0.67% |
| oracle | -1,195 | -0.55% |
| snake_viper_tick | -1,606 | -0.84% |
| snake_viper_wild | -1,647 | -0.84% |

Average per day so far: unified Rs +571, benchmark Rs +530, intramonth Rs +349, oracle Rs +326, random_hold Rs +265, snake_abs_exit Rs +243, intraweek Rs +167, snake_abs_exit_conv Rs +164, benchmark_smallcap Rs +125, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -128, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -255, gold Rs -550

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.