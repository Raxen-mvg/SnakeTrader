# Paper trading report

Updated 2026-12-01 12:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,117 | +13.06% | 0 | - | 237 |
| unified | 226,060 | +13.03% | 0 | - | 236 |
| intramonth | 212,960 | +6.48% | 0 | - | 235 |
| oracle | 212,866 | +6.43% | 0 | - | 233 |
| random_hold | 211,322 | +5.66% | 15 | 73% | 1,219 |
| intraweek | 208,522 | +4.26% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,380 | +3.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,898 | +3.45% | 3 | 67% | 385 |
| benchmark_smallcap | 204,483 | +2.24% | 0 | - | 237 |
| nifty_calls | 202,198 | +1.10% | 3 | 33% | 231 |
| snake_abs | 200,259 | +0.13% | 1 | 100% | 255 |
| snake_abs_conv | 200,065 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,640 | -0.18% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,937 | -2.53% | 16 | 44% | 2,768 |
| snake_anaconda | 192,292 | -3.85% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,589 | -16.21% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,491 (-5.25%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,010 | +2.05% |
| snake_viper_tick | +3,944 | +2.06% |
| snake_abs_exit | +3,381 | +1.66% |
| snake_abs_exit_conv | +1,715 | +0.84% |
| snake_abs | +1,412 | +0.71% |
| snake_abs_conv | +1,403 | +0.71% |
| benchmark_smallcap | +1,345 | +0.66% |
| snake_anaconda | +882 | +0.46% |
| random_hold | +783 | +0.37% |
| intraweek | +778 | +0.38% |
| oracle | +270 | +0.13% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -106 | -0.05% |
| benchmark | -413 | -0.18% |
| intramonth | -440 | -0.21% |
| gold | -806 | -0.48% |
| nifty_calls | -5,318 | -2.56% |

Average per day so far: benchmark Rs +594, unified Rs +592, intramonth Rs +295, oracle Rs +292, random_hold Rs +257, intraweek Rs +194, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +168, benchmark_smallcap Rs +112, nifty_calls Rs +50, snake_abs Rs +6, snake_abs_conv Rs +2, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -153, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -737

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.