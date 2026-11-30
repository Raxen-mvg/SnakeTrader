# Paper trading report

Updated 2026-11-30 12:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 225,780 | +12.89% | 0 | - | 237 |
| unified | 225,714 | +12.86% | 0 | - | 236 |
| intramonth | 213,015 | +6.51% | 0 | - | 235 |
| oracle | 212,774 | +6.39% | 0 | - | 233 |
| random_hold | 210,667 | +5.33% | 14 | 71% | 1,093 |
| intraweek | 207,290 | +3.65% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,621 | +2.81% | 2 | 50% | 345 |
| snake_abs_exit | 204,927 | +2.46% | 2 | 50% | 345 |
| nifty_calls | 204,063 | +2.03% | 3 | 33% | 231 |
| benchmark_smallcap | 203,105 | +1.55% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,502 | -0.25% | 1 | 100% | 255 |
| snake_abs_conv | 199,321 | -0.34% | 1 | 100% | 255 |
| snake_viper_wild | 197,426 | -1.29% | 17 | 47% | 2,973 |
| snake_viper_tick | 192,739 | -3.63% | 16 | 44% | 2,768 |
| snake_anaconda | 192,602 | -3.70% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,446 | -15.28% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,656 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,571 | +2.37% |
| snake_viper_tick | +3,161 | +1.67% |
| benchmark | +2,341 | +1.05% |
| unified | +2,248 | +1.01% |
| nifty_calls | +2,227 | +1.10% |
| intramonth | +1,853 | +0.88% |
| benchmark_smallcap | +1,659 | +0.82% |
| oracle | +1,174 | +0.56% |
| snake_abs_exit | +634 | +0.31% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -192 | -0.10% |
| snake_abs | -202 | -0.10% |
| snake_anaconda | -422 | -0.22% |
| intraweek | -606 | -0.29% |
| random_hold | -699 | -0.33% |
| snake_abs_exit_conv | -914 | -0.44% |
| gold | -1,184 | -0.69% |

Average per day so far: benchmark Rs +600, unified Rs +598, intramonth Rs +303, oracle Rs +297, random_hold Rs +248, intraweek Rs +170, snake_abs_exit_conv Rs +141, snake_abs_exit Rs +123, nifty_calls Rs +94, benchmark_smallcap Rs +80, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -12, snake_abs_conv Rs -17, snake_viper_wild Rs -74, snake_anaconda Rs -195, snake_viper_tick Rs -227, snake_nonews Rs -270, snake Rs -289, gold Rs -711

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.