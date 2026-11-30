# Paper trading report

Updated 2026-11-30 12:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,132 | +13.07% | 0 | - | 236 |
| benchmark | 225,428 | +12.71% | 0 | - | 237 |
| intramonth | 213,494 | +6.75% | 0 | - | 235 |
| oracle | 212,118 | +6.06% | 0 | - | 233 |
| random_hold | 210,634 | +5.32% | 14 | 71% | 1,093 |
| intraweek | 206,836 | +3.42% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,497 | +2.75% | 2 | 50% | 345 |
| snake_abs_exit | 204,875 | +2.44% | 2 | 50% | 345 |
| benchmark_smallcap | 203,060 | +1.53% | 0 | - | 237 |
| nifty_calls | 202,324 | +1.16% | 3 | 33% | 231 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,399 | -0.30% | 1 | 100% | 255 |
| snake_abs_conv | 199,215 | -0.39% | 1 | 100% | 255 |
| snake_viper_wild | 196,070 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 192,171 | -3.92% | 3 | 33% | 374 |
| snake_viper_tick | 191,431 | -4.28% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,331 | -15.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,618 (-5.19%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,215 | +1.67% |
| unified | +2,666 | +1.19% |
| intramonth | +2,332 | +1.10% |
| benchmark | +1,989 | +0.89% |
| snake_viper_tick | +1,854 | +0.98% |
| benchmark_smallcap | +1,614 | +0.80% |
| snake_abs_exit | +581 | +0.28% |
| oracle | +518 | +0.24% |
| nifty_calls | +488 | +0.24% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -298 | -0.15% |
| snake_abs | -305 | -0.15% |
| random_hold | -732 | -0.35% |
| snake_anaconda | -853 | -0.44% |
| snake_abs_exit_conv | -1,038 | -0.50% |
| intraweek | -1,059 | -0.51% |
| gold | -1,299 | -0.76% |

Average per day so far: unified Rs +608, benchmark Rs +591, intramonth Rs +314, oracle Rs +282, random_hold Rs +247, intraweek Rs +159, snake_abs_exit_conv Rs +137, snake_abs_exit Rs +122, benchmark_smallcap Rs +78, nifty_calls Rs +54, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -15, snake_abs_conv Rs -20, snake_viper_wild Rs -112, snake_anaconda Rs -206, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.