# Paper trading report

Updated 2026-11-30 13:37 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,247 | +13.12% | 0 | - | 237 |
| unified | 225,956 | +12.98% | 0 | - | 236 |
| intramonth | 213,187 | +6.59% | 0 | - | 235 |
| oracle | 213,045 | +6.52% | 0 | - | 233 |
| random_hold | 210,708 | +5.35% | 14 | 71% | 1,093 |
| intraweek | 207,596 | +3.80% | 45 | 51% | 4,937 |
| nifty_calls | 206,366 | +3.18% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,644 | +2.82% | 2 | 50% | 345 |
| snake_abs_exit | 204,594 | +2.30% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,576 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,388 | -0.31% | 1 | 100% | 255 |
| snake_viper_wild | 196,616 | -1.69% | 17 | 47% | 2,973 |
| snake_anaconda | 192,149 | -3.93% | 3 | 33% | 374 |
| snake_viper_tick | 191,944 | -4.03% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,167 | -15.42% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,789 (-5.11%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,530 | +2.25% |
| snake_viper_wild | +3,761 | +1.95% |
| benchmark | +2,808 | +1.26% |
| unified | +2,490 | +1.11% |
| snake_viper_tick | +2,366 | +1.25% |
| intramonth | +2,026 | +0.96% |
| benchmark_smallcap | +1,850 | +0.92% |
| oracle | +1,445 | +0.68% |
| snake_abs_exit | +300 | +0.15% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -126 | -0.06% |
| snake_abs | -128 | -0.06% |
| intraweek | -299 | -0.14% |
| random_hold | -658 | -0.31% |
| snake_anaconda | -876 | -0.45% |
| snake_abs_exit_conv | -891 | -0.43% |
| gold | -1,463 | -0.86% |

Average per day so far: benchmark Rs +610, unified Rs +604, intramonth Rs +307, oracle Rs +303, random_hold Rs +249, intraweek Rs +177, nifty_calls Rs +148, snake_abs_exit_conv Rs +141, snake_abs_exit Rs +115, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -10, snake_abs_conv Rs -15, snake_viper_wild Rs -97, snake_anaconda Rs -207, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.