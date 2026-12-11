# Paper trading report

Updated 2026-12-11 15:28 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,576 | +13.29% | 0 | - | 237 |
| unified | 222,091 | +11.05% | 0 | - | 236 |
| oracle | 215,487 | +7.74% | 1 | 0% | 279 |
| random_hold | 212,676 | +6.34% | 16 | 69% | 1,247 |
| intramonth | 212,131 | +6.07% | 0 | - | 235 |
| snake_abs_exit | 210,193 | +5.10% | 2 | 50% | 345 |
| intraweek | 207,842 | +3.92% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 205,740 | +2.87% | 3 | 67% | 414 |
| benchmark_smallcap | 204,147 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 197,536 | -1.23% | 1 | 100% | 255 |
| snake_abs_conv | 197,379 | -1.31% | 1 | 100% | 255 |
| snake_anaconda | 192,099 | -3.95% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_wild | 187,775 | -6.11% | 19 | 42% | 3,269 |
| snake_viper_tick | 183,418 | -8.29% | 18 | 39% | 3,056 |
| gold | 171,715 | -14.14% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,443 (-5.78%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,568 | +0.70% |
| intraweek | +1,109 | +0.54% |
| random_hold | +125 | +0.06% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| benchmark_smallcap | -482 | -0.24% |
| snake_abs_exit | -1,124 | -0.53% |
| snake_viper_wild | -1,267 | -0.67% |
| snake_viper_tick | -1,280 | -0.69% |
| oracle | -1,511 | -0.70% |
| snake_anaconda | -1,637 | -0.84% |
| gold | -1,660 | -0.96% |
| snake_abs_exit_conv | -2,384 | -1.15% |
| snake_abs_conv | -2,903 | -1.45% |
| snake_abs | -2,905 | -1.45% |
| unified | -3,856 | -1.71% |
| intramonth | -4,383 | -2.02% |

Average per day so far: benchmark Rs +511, unified Rs +425, oracle Rs +298, random_hold Rs +244, intramonth Rs +233, snake_abs_exit Rs +208, intraweek Rs +151, snake_abs_exit_conv Rs +117, benchmark_smallcap Rs +86, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -49, snake_abs_conv Rs -53, snake_anaconda Rs -168, nifty_calls Rs -203, snake_nonews Rs -222, snake Rs -238, snake_viper_wild Rs -278, snake_viper_tick Rs -404, gold Rs -544

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.