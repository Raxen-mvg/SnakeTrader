# Paper trading report

Updated 2026-11-30 10:08 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,808 | +12.90% | 0 | - | 236 |
| benchmark | 224,778 | +12.39% | 0 | - | 237 |
| intramonth | 213,173 | +6.59% | 0 | - | 235 |
| oracle | 213,031 | +6.52% | 0 | - | 233 |
| random_hold | 211,565 | +5.78% | 14 | 71% | 1,093 |
| snake_abs_exit_conv | 208,851 | +4.42% | 2 | 50% | 345 |
| intraweek | 208,009 | +4.00% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,718 | +3.86% | 2 | 50% | 345 |
| benchmark_smallcap | 203,262 | +1.63% | 0 | - | 237 |
| snake_abs | 202,509 | +1.25% | 1 | 100% | 255 |
| snake_abs_conv | 202,367 | +1.18% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| nifty_calls | 199,511 | -0.24% | 3 | 33% | 231 |
| snake_viper_wild | 196,067 | -1.97% | 17 | 47% | 2,973 |
| snake_anaconda | 195,440 | -2.28% | 3 | 33% | 374 |
| snake_viper_tick | 191,418 | -4.29% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 170,301 | -14.85% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,302 (-4.85%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,424 | +1.68% |
| snake_viper_wild | +3,212 | +1.67% |
| snake_abs_conv | +2,853 | +1.43% |
| snake_abs | +2,805 | +1.41% |
| snake_anaconda | +2,416 | +1.25% |
| unified | +2,343 | +1.05% |
| snake_abs_exit_conv | +2,316 | +1.12% |
| intramonth | +2,011 | +0.95% |
| snake_viper_tick | +1,841 | +0.97% |
| benchmark_smallcap | +1,816 | +0.90% |
| oracle | +1,431 | +0.68% |
| benchmark | +1,339 | +0.60% |
| random_hold | +199 | +0.09% |
| intraweek | +114 | +0.06% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold | -329 | -0.19% |
| nifty_calls | -2,325 | -1.15% |

Average per day so far: unified Rs +600, benchmark Rs +576, intramonth Rs +306, oracle Rs +303, random_hold Rs +269, snake_abs_exit_conv Rs +221, snake_abs_exit Rs +193, intraweek Rs +186, benchmark_smallcap Rs +84, snake_abs Rs +61, snake_abs_conv Rs +59, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, nifty_calls Rs -11, snake_viper_wild Rs -112, snake_anaconda Rs -120, snake_viper_tick Rs -268, snake_nonews Rs -270, snake Rs -289, gold Rs -691

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.