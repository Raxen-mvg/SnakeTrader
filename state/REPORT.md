# Paper trading report

Updated 2026-11-30 14:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,163 | +13.08% | 0 | - | 237 |
| unified | 225,864 | +12.93% | 0 | - | 236 |
| intramonth | 213,111 | +6.56% | 0 | - | 235 |
| oracle | 212,660 | +6.33% | 0 | - | 233 |
| random_hold | 210,687 | +5.34% | 14 | 71% | 1,093 |
| intraweek | 207,386 | +3.69% | 45 | 51% | 4,937 |
| nifty_calls | 206,003 | +3.00% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,526 | +2.76% | 2 | 50% | 345 |
| snake_abs_exit | 204,525 | +2.26% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,356 | -0.32% | 1 | 100% | 255 |
| snake_abs_conv | 199,170 | -0.41% | 1 | 100% | 255 |
| snake_viper_wild | 195,558 | -2.22% | 17 | 47% | 2,973 |
| snake_anaconda | 191,854 | -4.07% | 3 | 33% | 374 |
| snake_viper_tick | 190,921 | -4.54% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,624 | -15.69% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,660 (-5.17%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,167 | +2.06% |
| benchmark | +2,723 | +1.22% |
| snake_viper_wild | +2,703 | +1.40% |
| unified | +2,399 | +1.07% |
| intramonth | +1,949 | +0.92% |
| benchmark_smallcap | +1,850 | +0.92% |
| snake_viper_tick | +1,343 | +0.71% |
| oracle | +1,060 | +0.50% |
| snake_abs_exit | +231 | +0.11% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake_abs_conv | -343 | -0.17% |
| snake_abs | -347 | -0.17% |
| intraweek | -510 | -0.24% |
| random_hold | -679 | -0.32% |
| snake_abs_exit_conv | -1,009 | -0.49% |
| snake_anaconda | -1,171 | -0.61% |
| gold | -2,006 | -1.18% |

Average per day so far: benchmark Rs +608, unified Rs +601, intramonth Rs +305, oracle Rs +294, random_hold Rs +249, intraweek Rs +172, nifty_calls Rs +140, snake_abs_exit_conv Rs +138, snake_abs_exit Rs +113, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -16, snake_abs_conv Rs -21, snake_viper_wild Rs -127, snake_anaconda Rs -214, snake_nonews Rs -270, snake_viper_tick Rs -284, snake Rs -289, gold Rs -730

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.