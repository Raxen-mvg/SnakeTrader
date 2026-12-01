# Paper trading report

Updated 2026-12-01 12:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| unified | 225,956 | +12.98% | 0 | - | 236 |
| intramonth | 213,043 | +6.52% | 0 | - | 235 |
| oracle | 212,852 | +6.43% | 0 | - | 233 |
| random_hold | 211,332 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,551 | +4.28% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,436 | +3.72% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,916 | +3.46% | 3 | 67% | 385 |
| nifty_calls | 204,617 | +2.31% | 3 | 33% | 231 |
| benchmark_smallcap | 204,573 | +2.29% | 0 | - | 237 |
| snake_abs | 200,255 | +0.13% | 1 | 100% | 255 |
| snake_abs_conv | 200,060 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,934 | -0.03% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,223 | -2.39% | 16 | 44% | 2,768 |
| snake_anaconda | 192,322 | -3.84% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,506 | -16.25% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,697 (-5.15%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,304 | +2.20% |
| snake_viper_tick | +4,231 | +2.21% |
| snake_abs_exit | +3,437 | +1.69% |
| snake_abs_exit_conv | +1,733 | +0.84% |
| benchmark_smallcap | +1,435 | +0.71% |
| snake_abs | +1,408 | +0.71% |
| snake_abs_conv | +1,398 | +0.70% |
| snake_anaconda | +912 | +0.48% |
| intraweek | +807 | +0.39% |
| random_hold | +793 | +0.38% |
| oracle | +256 | +0.12% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| benchmark | -31 | -0.01% |
| unified | -210 | -0.09% |
| intramonth | -357 | -0.17% |
| gold | -888 | -0.53% |
| nifty_calls | -2,899 | -1.40% |

Average per day so far: benchmark Rs +602, unified Rs +590, intramonth Rs +296, oracle Rs +292, random_hold Rs +258, intraweek Rs +194, snake_abs_exit Rs +181, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +114, nifty_calls Rs +105, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -2, snake_viper_tick Rs -145, snake_anaconda Rs -197, snake_nonews Rs -264, snake Rs -282, gold Rs -738

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.