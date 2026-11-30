# Paper trading report

Updated 2026-11-30 14:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,132 | +13.07% | 0 | - | 237 |
| unified | 226,069 | +13.03% | 0 | - | 236 |
| intramonth | 213,268 | +6.63% | 0 | - | 235 |
| oracle | 213,082 | +6.54% | 0 | - | 233 |
| random_hold | 210,713 | +5.36% | 14 | 71% | 1,093 |
| intraweek | 207,226 | +3.61% | 45 | 51% | 4,937 |
| nifty_calls | 205,121 | +2.56% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,038 | +2.52% | 2 | 50% | 345 |
| snake_abs_exit | 204,048 | +2.02% | 2 | 50% | 345 |
| benchmark_smallcap | 203,385 | +1.69% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,905 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,719 | -0.64% | 1 | 100% | 255 |
| snake_viper_wild | 196,611 | -1.70% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,940 | -4.03% | 16 | 44% | 2,768 |
| snake_anaconda | 191,608 | -4.20% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,734 (-5.13%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,756 | +1.95% |
| nifty_calls | +3,285 | +1.63% |
| benchmark | +2,693 | +1.21% |
| unified | +2,603 | +1.17% |
| snake_viper_tick | +2,362 | +1.25% |
| intramonth | +2,106 | +1.00% |
| benchmark_smallcap | +1,939 | +0.96% |
| oracle | +1,482 | +0.70% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -246 | -0.12% |
| random_hold | -653 | -0.31% |
| intraweek | -669 | -0.32% |
| snake_abs_conv | -794 | -0.40% |
| snake_abs | -799 | -0.40% |
| snake_anaconda | -1,416 | -0.73% |
| snake_abs_exit_conv | -1,497 | -0.72% |
| gold | -1,989 | -1.17% |

Average per day so far: benchmark Rs +608, unified Rs +606, intramonth Rs +309, oracle Rs +304, random_hold Rs +249, intraweek Rs +168, snake_abs_exit_conv Rs +126, nifty_calls Rs +119, snake_abs_exit Rs +101, benchmark_smallcap Rs +87, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -27, snake_abs_conv Rs -32, snake_viper_wild Rs -97, snake_anaconda Rs -221, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.