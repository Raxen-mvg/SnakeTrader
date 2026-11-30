# Paper trading report

Updated 2026-11-30 13:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,247 | +13.12% | 0 | - | 237 |
| unified | 225,754 | +12.88% | 0 | - | 236 |
| intramonth | 212,930 | +6.46% | 0 | - | 235 |
| oracle | 212,230 | +6.12% | 0 | - | 233 |
| random_hold | 210,755 | +5.38% | 14 | 71% | 1,093 |
| intraweek | 207,372 | +3.69% | 45 | 51% | 4,937 |
| nifty_calls | 206,245 | +3.12% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,273 | +2.64% | 2 | 50% | 345 |
| snake_abs_exit | 204,405 | +2.20% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,120 | -0.44% | 1 | 100% | 255 |
| snake_abs_conv | 198,932 | -0.53% | 1 | 100% | 255 |
| snake_viper_wild | 195,096 | -2.45% | 17 | 47% | 2,973 |
| snake_anaconda | 191,680 | -4.16% | 3 | 33% | 374 |
| snake_viper_tick | 190,478 | -4.76% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,150 | -15.43% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,530 (-5.23%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,410 | +2.19% |
| benchmark | +2,808 | +1.26% |
| unified | +2,288 | +1.02% |
| snake_viper_wild | +2,241 | +1.16% |
| benchmark_smallcap | +1,850 | +0.92% |
| intramonth | +1,769 | +0.84% |
| snake_viper_tick | +900 | +0.47% |
| oracle | +630 | +0.30% |
| snake_abs_exit | +111 | +0.06% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraweek | -523 | -0.25% |
| snake_abs_conv | -581 | -0.29% |
| snake_abs | -584 | -0.29% |
| random_hold | -611 | -0.29% |
| snake_abs_exit_conv | -1,262 | -0.61% |
| snake_anaconda | -1,344 | -0.70% |
| gold | -1,480 | -0.87% |

Average per day so far: benchmark Rs +610, unified Rs +599, intramonth Rs +301, oracle Rs +284, random_hold Rs +250, intraweek Rs +171, nifty_calls Rs +145, snake_abs_exit_conv Rs +132, snake_abs_exit Rs +110, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -21, snake_abs_conv Rs -27, snake_viper_wild Rs -140, snake_anaconda Rs -219, snake_nonews Rs -270, snake Rs -289, snake_viper_tick Rs -298, gold Rs -717

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.