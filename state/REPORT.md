# Paper trading report

Updated 2026-11-30 14:55 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,346 | +13.17% | 0 | - | 237 |
| unified | 226,246 | +13.12% | 0 | - | 236 |
| intramonth | 213,398 | +6.70% | 0 | - | 235 |
| oracle | 212,982 | +6.49% | 0 | - | 233 |
| random_hold | 210,422 | +5.21% | 14 | 71% | 1,093 |
| nifty_calls | 206,540 | +3.27% | 3 | 33% | 231 |
| intraweek | 206,339 | +3.17% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 205,334 | +2.67% | 2 | 50% | 345 |
| snake_abs_exit | 204,255 | +2.13% | 2 | 50% | 345 |
| benchmark_smallcap | 203,598 | +1.80% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,882 | -0.56% | 1 | 100% | 255 |
| snake_abs_conv | 198,701 | -0.65% | 1 | 100% | 255 |
| snake_viper_wild | 196,664 | -1.67% | 17 | 47% | 2,973 |
| snake_viper_tick | 191,991 | -4.00% | 16 | 44% | 2,768 |
| snake_anaconda | 191,778 | -4.11% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,695 (-5.15%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,705 | +2.33% |
| snake_viper_wild | +3,809 | +1.98% |
| benchmark | +2,907 | +1.30% |
| unified | +2,781 | +1.24% |
| snake_viper_tick | +2,413 | +1.27% |
| intramonth | +2,237 | +1.06% |
| benchmark_smallcap | +2,152 | +1.07% |
| oracle | +1,382 | +0.65% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -39 | -0.02% |
| snake_abs_conv | -812 | -0.41% |
| snake_abs | -822 | -0.41% |
| random_hold | -944 | -0.45% |
| snake_abs_exit_conv | -1,201 | -0.58% |
| snake_anaconda | -1,246 | -0.65% |
| intraweek | -1,557 | -0.75% |
| gold | -1,989 | -1.17% |

Average per day so far: benchmark Rs +613, unified Rs +610, intramonth Rs +312, oracle Rs +302, random_hold Rs +242, nifty_calls Rs +152, intraweek Rs +147, snake_abs_exit_conv Rs +133, snake_abs_exit Rs +106, benchmark_smallcap Rs +92, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -27, snake_abs_conv Rs -32, snake_viper_wild Rs -95, snake_anaconda Rs -216, snake_viper_tick Rs -250, snake_nonews Rs -270, snake Rs -289, gold Rs -729

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.