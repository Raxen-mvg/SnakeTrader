# Paper trading report

Updated 2026-12-01 13:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,337 | +13.17% | 0 | - | 236 |
| benchmark | 226,270 | +13.13% | 0 | - | 237 |
| intramonth | 213,324 | +6.66% | 0 | - | 235 |
| oracle | 211,803 | +5.90% | 0 | - | 233 |
| random_hold | 211,271 | +5.63% | 15 | 73% | 1,219 |
| intraweek | 208,573 | +4.29% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,265 | +3.63% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,881 | +3.44% | 3 | 67% | 385 |
| benchmark_smallcap | 204,696 | +2.35% | 0 | - | 237 |
| nifty_calls | 202,331 | +1.17% | 3 | 33% | 231 |
| snake_abs | 200,398 | +0.20% | 1 | 100% | 255 |
| snake_abs_conv | 200,205 | +0.10% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,442 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,779 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 192,222 | -3.89% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,065 | -15.97% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,446 (-5.28%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,266 | +1.60% |
| snake_viper_wild | +2,812 | +1.44% |
| snake_viper_tick | +2,786 | +1.46% |
| snake_abs_exit_conv | +1,698 | +0.83% |
| benchmark_smallcap | +1,558 | +0.77% |
| snake_abs | +1,550 | +0.78% |
| snake_abs_conv | +1,542 | +0.78% |
| intraweek | +829 | +0.40% |
| snake_anaconda | +812 | +0.42% |
| random_hold | +732 | +0.35% |
| unified | +171 | +0.08% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intramonth | -76 | -0.04% |
| benchmark | -260 | -0.12% |
| gold | -329 | -0.20% |
| oracle | -793 | -0.37% |
| nifty_calls | -5,185 | -2.50% |

Average per day so far: unified Rs +599, benchmark Rs +597, intramonth Rs +303, oracle Rs +268, random_hold Rs +256, intraweek Rs +195, snake_abs_exit Rs +177, snake_abs_exit_conv Rs +168, benchmark_smallcap Rs +117, nifty_calls Rs +53, snake_abs Rs +9, snake_abs_conv Rs +5, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -43, snake_viper_tick Rs -189, snake_anaconda Rs -199, snake_nonews Rs -264, snake Rs -282, gold Rs -726

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.