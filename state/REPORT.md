# Paper trading report

Updated 2026-12-09 14:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,424 | +14.21% | 0 | - | 236 |
| benchmark | 226,033 | +13.02% | 0 | - | 237 |
| intramonth | 217,416 | +8.71% | 0 | - | 235 |
| oracle | 215,963 | +7.98% | 1 | 0% | 279 |
| random_hold | 212,898 | +6.45% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,983 | +5.49% | 2 | 50% | 345 |
| intraweek | 208,216 | +4.11% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,828 | +3.91% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,594 | -0.70% | 1 | 100% | 255 |
| snake_abs_conv | 198,430 | -0.79% | 1 | 100% | 255 |
| snake_viper_wild | 195,964 | -2.02% | 19 | 42% | 3,269 |
| snake_anaconda | 191,581 | -4.21% | 3 | 33% | 374 |
| snake_viper_tick | 191,409 | -4.29% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,211 | -13.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,208 (-4.40%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,079 | +0.52% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +336 | +0.16% |
| snake_abs_exit_conv | +176 | +0.09% |
| snake_abs_conv | +61 | +0.03% |
| snake_abs | +34 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_exit | -47 | -0.02% |
| intramonth | -121 | -0.06% |
| snake_viper_tick | -269 | -0.14% |
| snake_viper_wild | -296 | -0.15% |
| unified | -376 | -0.16% |
| gold | -477 | -0.27% |
| benchmark | -689 | -0.30% |
| snake_anaconda | -702 | -0.36% |
| oracle | -1,531 | -0.70% |

Average per day so far: unified Rs +568, benchmark Rs +521, intramonth Rs +348, oracle Rs +319, random_hold Rs +258, snake_abs_exit Rs +234, snake_abs_exit_conv Rs +167, intraweek Rs +164, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -33, snake_viper_wild Rs -96, snake_anaconda Rs -187, nifty_calls Rs -211, snake_viper_tick Rs -220, snake_nonews Rs -231, snake Rs -248, gold Rs -536

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.