# Paper trading report

Updated 2026-11-30 09:48 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,239 | +13.12% | 0 | - | 236 |
| benchmark | 225,336 | +12.67% | 0 | - | 237 |
| intramonth | 213,673 | +6.84% | 0 | - | 235 |
| oracle | 213,295 | +6.65% | 0 | - | 233 |
| random_hold | 211,659 | +5.83% | 14 | 71% | 1,093 |
| intraweek | 208,360 | +4.18% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,747 | +3.87% | 2 | 50% | 345 |
| snake_abs_exit | 206,793 | +3.40% | 2 | 50% | 345 |
| benchmark_smallcap | 203,788 | +1.89% | 0 | - | 237 |
| nifty_calls | 201,853 | +0.93% | 3 | 33% | 231 |
| snake_abs | 201,529 | +0.77% | 1 | 100% | 255 |
| snake_abs_conv | 201,367 | +0.68% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 195,584 | -2.21% | 17 | 47% | 2,973 |
| snake_anaconda | 194,650 | -2.67% | 3 | 33% | 374 |
| snake_viper_tick | 190,956 | -4.52% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,038 | -14.98% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,451 (-4.77%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| unified | +2,773 | +1.24% |
| snake_viper_wild | +2,729 | +1.42% |
| intramonth | +2,512 | +1.19% |
| snake_abs_exit | +2,500 | +1.22% |
| benchmark_smallcap | +2,343 | +1.16% |
| benchmark | +1,897 | +0.85% |
| snake_abs_conv | +1,854 | +0.93% |
| snake_abs | +1,825 | +0.91% |
| oracle | +1,695 | +0.80% |
| snake_anaconda | +1,625 | +0.84% |
| snake_viper_tick | +1,378 | +0.73% |
| snake_abs_exit_conv | +1,212 | +0.59% |
| intraweek | +465 | +0.22% |
| random_hold | +294 | +0.14% |
| nifty_calls | +17 | +0.01% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -592 | -0.35% |

Average per day so far: unified Rs +610, benchmark Rs +589, intramonth Rs +318, oracle Rs +309, random_hold Rs +271, intraweek Rs +194, snake_abs_exit_conv Rs +194, snake_abs_exit Rs +170, benchmark_smallcap Rs +97, nifty_calls Rs +43, snake_abs Rs +37, snake_abs_conv Rs +34, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -126, snake_anaconda Rs -141, snake_nonews Rs -270, snake_viper_tick Rs -283, snake Rs -289, gold Rs -697

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.