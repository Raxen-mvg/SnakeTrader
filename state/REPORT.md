# Paper trading report

Updated 2026-12-01 12:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,920 | +13.46% | 0 | - | 237 |
| unified | 226,070 | +13.04% | 0 | - | 236 |
| intramonth | 213,048 | +6.52% | 0 | - | 235 |
| oracle | 212,668 | +6.33% | 0 | - | 233 |
| random_hold | 211,427 | +5.71% | 15 | 73% | 1,219 |
| intraweek | 208,671 | +4.33% | 45 | 51% | 4,937 |
| nifty_calls | 207,498 | +3.75% | 3 | 33% | 231 |
| snake_abs_exit | 207,162 | +3.58% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,672 | +3.34% | 3 | 67% | 385 |
| benchmark_smallcap | 204,674 | +2.34% | 0 | - | 237 |
| snake_abs | 200,033 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs_conv | 199,837 | -0.08% | 1 | 100% | 255 |
| snake_viper_wild | 199,762 | -0.12% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,054 | -2.47% | 16 | 44% | 2,768 |
| snake_anaconda | 192,097 | -3.95% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,539 | -16.23% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,945 (-5.03%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,131 | +2.11% |
| snake_viper_tick | +4,061 | +2.13% |
| snake_abs_exit | +3,163 | +1.55% |
| benchmark_smallcap | +1,536 | +0.76% |
| snake_abs_exit_conv | +1,489 | +0.73% |
| snake_abs | +1,185 | +0.60% |
| snake_abs_conv | +1,175 | +0.59% |
| intraweek | +927 | +0.45% |
| random_hold | +888 | +0.42% |
| snake_anaconda | +687 | +0.36% |
| benchmark | +390 | +0.17% |
| oracle | +72 | +0.03% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | -18 | -0.01% |
| unified | -96 | -0.04% |
| intramonth | -352 | -0.17% |
| gold | -855 | -0.51% |

Average per day so far: benchmark Rs +612, unified Rs +593, intramonth Rs +297, oracle Rs +288, random_hold Rs +260, intraweek Rs +197, snake_abs_exit Rs +175, nifty_calls Rs +170, snake_abs_exit_conv Rs +163, benchmark_smallcap Rs +117, snake_abs Rs +1, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs_conv Rs -4, snake_viper_wild Rs -7, snake_viper_tick Rs -150, snake_anaconda Rs -203, snake_nonews Rs -264, snake Rs -282, gold Rs -738

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.