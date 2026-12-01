# Paper trading report

Updated 2026-12-01 12:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,308 | +13.15% | 0 | - | 237 |
| unified | 226,070 | +13.04% | 0 | - | 236 |
| intramonth | 213,000 | +6.50% | 0 | - | 235 |
| oracle | 212,818 | +6.41% | 0 | - | 233 |
| random_hold | 211,367 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,577 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,471 | +3.73% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,000 | +3.50% | 3 | 67% | 385 |
| benchmark_smallcap | 204,573 | +2.29% | 0 | - | 237 |
| nifty_calls | 203,237 | +1.62% | 3 | 33% | 231 |
| snake_abs | 200,362 | +0.18% | 1 | 100% | 255 |
| snake_abs_conv | 200,168 | +0.08% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,808 | -0.10% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,101 | -2.45% | 16 | 44% | 2,768 |
| snake_anaconda | 192,402 | -3.80% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,539 | -16.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,598 (-5.20%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,178 | +2.13% |
| snake_viper_tick | +4,109 | +2.15% |
| snake_abs_exit | +3,472 | +1.70% |
| snake_abs_exit_conv | +1,817 | +0.89% |
| snake_abs | +1,515 | +0.76% |
| snake_abs_conv | +1,506 | +0.76% |
| benchmark_smallcap | +1,435 | +0.71% |
| snake_anaconda | +991 | +0.52% |
| intraweek | +833 | +0.40% |
| random_hold | +827 | +0.39% |
| oracle | +221 | +0.10% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -96 | -0.04% |
| benchmark | -222 | -0.10% |
| intramonth | -400 | -0.19% |
| gold | -855 | -0.51% |
| nifty_calls | -4,279 | -2.06% |

Average per day so far: benchmark Rs +598, unified Rs +593, intramonth Rs +295, oracle Rs +291, random_hold Rs +258, intraweek Rs +195, snake_abs_exit Rs +182, snake_abs_exit_conv Rs +171, benchmark_smallcap Rs +114, nifty_calls Rs +74, snake_abs Rs +9, snake_abs_conv Rs +4, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -5, snake_viper_tick Rs -148, snake_anaconda Rs -195, snake_nonews Rs -264, snake Rs -282, gold Rs -738

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.