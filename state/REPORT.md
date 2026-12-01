# Paper trading report

Updated 2026-12-01 09:24 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,385 | +13.19% | 0 | - | 237 |
| unified | 225,887 | +12.94% | 0 | - | 236 |
| intramonth | 213,286 | +6.64% | 0 | - | 235 |
| oracle | 212,658 | +6.33% | 0 | - | 233 |
| random_hold | 211,409 | +5.71% | 14 | 71% | 1,093 |
| intraweek | 207,903 | +3.95% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 207,070 | +3.54% | 2 | 50% | 345 |
| snake_abs_exit | 206,812 | +3.41% | 2 | 50% | 345 |
| nifty_calls | 205,048 | +2.52% | 3 | 33% | 231 |
| benchmark_smallcap | 204,741 | +2.37% | 0 | - | 237 |
| snake_abs | 200,646 | +0.32% | 1 | 100% | 255 |
| snake_abs_conv | 200,470 | +0.23% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,402 | -0.30% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,707 | -2.65% | 16 | 44% | 2,768 |
| snake_anaconda | 193,091 | -3.45% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,799 | -16.60% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,714 (-5.14%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,772 | +1.93% |
| snake_viper_tick | +3,715 | +1.95% |
| snake_abs_exit | +2,813 | +1.38% |
| snake_abs_exit_conv | +1,887 | +0.92% |
| snake_abs_conv | +1,808 | +0.91% |
| snake_abs | +1,799 | +0.90% |
| snake_anaconda | +1,681 | +0.88% |
| benchmark_smallcap | +1,603 | +0.79% |
| random_hold | +870 | +0.41% |
| intraweek | +159 | +0.08% |
| oracle | +61 | +0.03% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| intramonth | -113 | -0.05% |
| benchmark | -145 | -0.06% |
| unified | -279 | -0.12% |
| gold | -1,595 | -0.95% |
| nifty_calls | -2,468 | -1.19% |

Average per day so far: benchmark Rs +600, unified Rs +588, intramonth Rs +302, oracle Rs +288, random_hold Rs +259, intraweek Rs +180, snake_abs_exit_conv Rs +172, snake_abs_exit Rs +166, benchmark_smallcap Rs +119, nifty_calls Rs +115, snake_abs Rs +15, snake_abs_conv Rs +11, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -17, snake_viper_tick Rs -160, snake_anaconda Rs -177, snake_nonews Rs -264, snake Rs -282, gold Rs -755

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.