# Paper trading report

Updated 2026-12-01 10:39 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,298 | +13.15% | 0 | - | 236 |
| benchmark | 226,270 | +13.13% | 0 | - | 237 |
| intramonth | 213,552 | +6.78% | 0 | - | 235 |
| oracle | 212,686 | +6.34% | 0 | - | 233 |
| random_hold | 211,022 | +5.51% | 15 | 73% | 1,219 |
| intraweek | 208,141 | +4.07% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,452 | +3.23% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,373 | +3.19% | 3 | 67% | 385 |
| benchmark_smallcap | 204,764 | +2.38% | 0 | - | 237 |
| nifty_calls | 203,653 | +1.83% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,977 | -0.01% | 1 | 100% | 255 |
| snake_abs_conv | 199,789 | -0.11% | 1 | 100% | 255 |
| snake_viper_wild | 198,447 | -0.78% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,781 | -3.11% | 16 | 44% | 2,768 |
| snake_anaconda | 191,903 | -4.05% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,145 | -16.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,654 (-5.17%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,817 | +1.44% |
| snake_viper_tick | +2,788 | +1.46% |
| snake_abs_exit | +2,453 | +1.20% |
| benchmark_smallcap | +1,625 | +0.80% |
| snake_abs_exit_conv | +1,190 | +0.58% |
| snake_abs | +1,130 | +0.57% |
| snake_abs_conv | +1,126 | +0.57% |
| snake_anaconda | +493 | +0.26% |
| random_hold | +483 | +0.23% |
| intraweek | +398 | +0.19% |
| intramonth | +152 | +0.07% |
| unified | +132 | +0.06% |
| oracle | +89 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -260 | -0.12% |
| gold | -1,249 | -0.74% |
| nifty_calls | -3,863 | -1.86% |

Average per day so far: unified Rs +598, benchmark Rs +597, intramonth Rs +308, oracle Rs +288, random_hold Rs +250, intraweek Rs +185, snake_abs_exit Rs +157, snake_abs_exit_conv Rs +155, benchmark_smallcap Rs +119, nifty_calls Rs +83, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -1, snake_abs_conv Rs -5, snake_viper_wild Rs -43, snake_viper_tick Rs -188, snake_anaconda Rs -208, snake_nonews Rs -264, snake Rs -282, gold Rs -747

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.