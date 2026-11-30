# Paper trading report

Updated 2026-11-30 15:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,385 | +13.19% | 0 | - | 237 |
| unified | 226,164 | +13.08% | 0 | - | 236 |
| intramonth | 213,411 | +6.71% | 0 | - | 235 |
| oracle | 212,092 | +6.05% | 0 | - | 233 |
| random_hold | 210,087 | +5.04% | 14 | 71% | 1,093 |
| nifty_calls | 206,681 | +3.34% | 3 | 33% | 231 |
| intraweek | 206,331 | +3.17% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 204,805 | +2.40% | 2 | 50% | 345 |
| snake_abs_exit | 203,750 | +1.88% | 2 | 50% | 345 |
| benchmark_smallcap | 202,993 | +1.50% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,664 | -0.67% | 1 | 100% | 255 |
| snake_abs_conv | 198,472 | -0.76% | 1 | 100% | 255 |
| snake_viper_wild | 195,463 | -2.27% | 17 | 47% | 2,973 |
| snake_anaconda | 191,187 | -4.41% | 3 | 33% | 374 |
| snake_viper_tick | 190,832 | -4.58% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,526 | -15.74% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,376 (-5.31%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,845 | +2.40% |
| benchmark | +2,945 | +1.32% |
| unified | +2,699 | +1.21% |
| snake_viper_wild | +2,608 | +1.35% |
| intramonth | +2,250 | +1.06% |
| benchmark_smallcap | +1,547 | +0.77% |
| snake_viper_tick | +1,254 | +0.66% |
| oracle | +492 | +0.23% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -544 | -0.27% |
| snake_abs | -1,040 | -0.52% |
| snake_abs_conv | -1,041 | -0.52% |
| random_hold | -1,279 | -0.60% |
| intraweek | -1,565 | -0.75% |
| snake_abs_exit_conv | -1,730 | -0.84% |
| snake_anaconda | -1,838 | -0.95% |
| gold | -2,104 | -1.23% |

Average per day so far: benchmark Rs +614, unified Rs +608, intramonth Rs +312, oracle Rs +281, random_hold Rs +235, nifty_calls Rs +155, intraweek Rs +147, snake_abs_exit_conv Rs +120, snake_abs_exit Rs +94, benchmark_smallcap Rs +77, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -33, snake_abs_conv Rs -38, snake_viper_wild Rs -130, snake_anaconda Rs -232, snake_nonews Rs -270, snake_viper_tick Rs -286, snake Rs -289, gold Rs -732

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.