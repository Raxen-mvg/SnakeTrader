# Paper trading report

Updated 2026-12-01 12:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,507 | +13.25% | 0 | - | 237 |
| unified | 226,103 | +13.05% | 0 | - | 236 |
| intramonth | 213,120 | +6.56% | 0 | - | 235 |
| oracle | 212,701 | +6.35% | 0 | - | 233 |
| random_hold | 211,278 | +5.64% | 15 | 73% | 1,219 |
| intraweek | 208,523 | +4.26% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,221 | +3.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,696 | +3.35% | 3 | 67% | 385 |
| nifty_calls | 204,793 | +2.40% | 3 | 33% | 231 |
| benchmark_smallcap | 204,495 | +2.25% | 0 | - | 237 |
| snake_abs | 200,031 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,836 | -0.08% | 1 | 100% | 255 |
| snake_viper_wild | 199,762 | -0.12% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,054 | -2.47% | 16 | 44% | 2,768 |
| snake_anaconda | 192,095 | -3.95% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,523 | -16.24% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,700 (-5.15%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,131 | +2.11% |
| snake_viper_tick | +4,061 | +2.13% |
| snake_abs_exit | +3,222 | +1.58% |
| snake_abs_exit_conv | +1,513 | +0.74% |
| benchmark_smallcap | +1,356 | +0.67% |
| snake_abs | +1,183 | +0.59% |
| snake_abs_conv | +1,173 | +0.59% |
| intraweek | +780 | +0.38% |
| random_hold | +739 | +0.35% |
| snake_anaconda | +685 | +0.36% |
| oracle | +105 | +0.05% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| benchmark | -23 | -0.01% |
| unified | -63 | -0.03% |
| intramonth | -280 | -0.13% |
| gold | -871 | -0.52% |
| nifty_calls | -2,723 | -1.31% |

Average per day so far: benchmark Rs +602, unified Rs +593, intramonth Rs +298, oracle Rs +289, random_hold Rs +256, intraweek Rs +194, snake_abs_exit Rs +176, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +112, nifty_calls Rs +109, snake_abs Rs +1, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -4, snake_viper_wild Rs -7, snake_viper_tick Rs -150, snake_anaconda Rs -203, snake_nonews Rs -264, snake Rs -282, gold Rs -738

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.