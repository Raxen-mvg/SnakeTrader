# Paper trading report

Updated 2026-11-30 12:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,025 | +13.01% | 0 | - | 237 |
| unified | 225,495 | +12.75% | 0 | - | 236 |
| intramonth | 212,742 | +6.37% | 0 | - | 235 |
| oracle | 212,647 | +6.32% | 0 | - | 233 |
| random_hold | 210,671 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,364 | +3.68% | 45 | 51% | 4,937 |
| nifty_calls | 205,184 | +2.59% | 3 | 33% | 231 |
| snake_abs_exit_conv | 204,910 | +2.46% | 2 | 50% | 345 |
| snake_abs_exit | 204,096 | +2.05% | 2 | 50% | 345 |
| benchmark_smallcap | 203,161 | +1.58% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,708 | -0.65% | 1 | 100% | 255 |
| snake_abs_conv | 198,527 | -0.74% | 1 | 100% | 255 |
| snake_viper_wild | 196,350 | -1.82% | 17 | 47% | 2,973 |
| snake_anaconda | 191,801 | -4.10% | 3 | 33% | 374 |
| snake_viper_tick | 191,684 | -4.16% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,446 | -15.28% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,477 (-5.26%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,495 | +1.81% |
| nifty_calls | +3,349 | +1.66% |
| benchmark | +2,586 | +1.16% |
| snake_viper_tick | +2,106 | +1.11% |
| unified | +2,030 | +0.91% |
| benchmark_smallcap | +1,715 | +0.85% |
| intramonth | +1,580 | +0.75% |
| oracle | +1,047 | +0.49% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -198 | -0.10% |
| intraweek | -532 | -0.26% |
| random_hold | -695 | -0.33% |
| snake_abs_conv | -986 | -0.49% |
| snake_abs | -995 | -0.50% |
| gold | -1,184 | -0.69% |
| snake_anaconda | -1,224 | -0.63% |
| snake_abs_exit_conv | -1,625 | -0.79% |

Average per day so far: benchmark Rs +605, unified Rs +593, intramonth Rs +296, oracle Rs +294, random_hold Rs +248, intraweek Rs +171, snake_abs_exit_conv Rs +123, nifty_calls Rs +121, snake_abs_exit Rs +102, benchmark_smallcap Rs +81, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -32, snake_abs_conv Rs -37, snake_viper_wild Rs -104, snake_anaconda Rs -216, snake_viper_tick Rs -260, snake_nonews Rs -270, snake Rs -289, gold Rs -711

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.