# Paper trading report

Updated 2026-11-30 12:40 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,008 | +13.00% | 0 | - | 236 |
| benchmark | 225,734 | +12.87% | 0 | - | 237 |
| intramonth | 213,226 | +6.61% | 0 | - | 235 |
| oracle | 212,351 | +6.18% | 0 | - | 233 |
| random_hold | 210,675 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,333 | +3.67% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,547 | +2.77% | 2 | 50% | 345 |
| snake_abs_exit | 204,939 | +2.47% | 2 | 50% | 345 |
| nifty_calls | 203,866 | +1.93% | 3 | 33% | 231 |
| benchmark_smallcap | 203,105 | +1.55% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,497 | -0.25% | 1 | 100% | 255 |
| snake_abs_conv | 199,318 | -0.34% | 1 | 100% | 255 |
| snake_viper_wild | 195,779 | -2.11% | 17 | 47% | 2,973 |
| snake_anaconda | 192,328 | -3.84% | 3 | 33% | 374 |
| snake_viper_tick | 191,146 | -4.43% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,348 | -15.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,655 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,924 | +1.52% |
| unified | +2,543 | +1.14% |
| benchmark | +2,295 | +1.03% |
| intramonth | +2,065 | +0.98% |
| nifty_calls | +2,030 | +1.01% |
| benchmark_smallcap | +1,659 | +0.82% |
| snake_viper_tick | +1,568 | +0.83% |
| oracle | +751 | +0.35% |
| snake_abs_exit | +646 | +0.32% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -195 | -0.10% |
| snake_abs | -206 | -0.10% |
| intraweek | -562 | -0.27% |
| random_hold | -691 | -0.33% |
| snake_anaconda | -697 | -0.36% |
| snake_abs_exit_conv | -988 | -0.48% |
| gold | -1,282 | -0.75% |

Average per day so far: unified Rs +605, benchmark Rs +598, intramonth Rs +308, oracle Rs +287, random_hold Rs +248, intraweek Rs +171, snake_abs_exit_conv Rs +139, snake_abs_exit Rs +123, nifty_calls Rs +90, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -12, snake_abs_conv Rs -17, snake_viper_wild Rs -121, snake_anaconda Rs -202, snake_nonews Rs -270, snake_viper_tick Rs -277, snake Rs -289, gold Rs -713

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.