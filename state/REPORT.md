# Paper trading report

Updated 2026-12-08 14:13 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,881 | +14.44% | 0 | - | 236 |
| benchmark | 227,218 | +13.61% | 0 | - | 237 |
| oracle | 217,691 | +8.85% | 0 | - | 233 |
| intramonth | 217,541 | +8.77% | 0 | - | 235 |
| random_hold | 212,603 | +6.30% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,195 | +5.60% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,483 | +3.74% | 3 | 67% | 414 |
| intraweek | 207,082 | +3.54% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,302 | +2.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,781 | -0.61% | 1 | 100% | 255 |
| snake_abs_conv | 198,589 | -0.70% | 1 | 100% | 255 |
| snake_viper_wild | 195,984 | -2.01% | 19 | 42% | 3,269 |
| snake_anaconda | 192,411 | -3.79% | 3 | 33% | 374 |
| snake_viper_tick | 191,398 | -4.30% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,754 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,523 (-4.24%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,408 | +0.62% |
| benchmark_smallcap | +785 | +0.38% |
| oracle | +437 | +0.20% |
| snake_abs_exit | +430 | +0.20% |
| intramonth | +411 | +0.19% |
| unified | +274 | +0.12% |
| snake_anaconda | +163 | +0.09% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs | -223 | -0.11% |
| snake_abs_conv | -224 | -0.11% |
| random_hold | -311 | -0.15% |
| intraweek | -468 | -0.23% |
| snake_viper_wild | -622 | -0.32% |
| snake_viper_tick | -664 | -0.35% |
| gold | -690 | -0.40% |
| snake_abs_exit_conv | -912 | -0.44% |

Average per day so far: unified Rs +589, benchmark Rs +555, oracle Rs +361, intramonth Rs +358, random_hold Rs +257, snake_abs_exit Rs +243, snake_abs_exit_conv Rs +163, intraweek Rs +145, benchmark_smallcap Rs +118, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -98, snake_anaconda Rs -172, nifty_calls Rs -215, snake_viper_tick Rs -226, snake_nonews Rs -236, snake Rs -253, gold Rs -536

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.