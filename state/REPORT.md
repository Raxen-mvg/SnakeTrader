# Paper trading report

Updated 2026-12-01 09:28 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,736 | +13.37% | 0 | - | 237 |
| unified | 226,153 | +13.08% | 0 | - | 236 |
| intramonth | 213,385 | +6.69% | 0 | - | 235 |
| oracle | 212,685 | +6.34% | 0 | - | 233 |
| random_hold | 211,429 | +5.71% | 14 | 71% | 1,093 |
| intraweek | 207,834 | +3.92% | 45 | 51% | 4,937 |
| nifty_calls | 207,131 | +3.57% | 3 | 33% | 231 |
| snake_abs_exit_conv | 207,064 | +3.53% | 2 | 50% | 345 |
| snake_abs_exit | 206,781 | +3.39% | 2 | 50% | 345 |
| benchmark_smallcap | 204,786 | +2.39% | 0 | - | 237 |
| snake_abs | 200,816 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,638 | +0.32% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,704 | -0.15% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,004 | -2.50% | 16 | 44% | 2,768 |
| snake_anaconda | 193,249 | -3.38% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,997 | -16.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,955 (-5.02%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,074 | +2.08% |
| snake_viper_tick | +4,011 | +2.10% |
| snake_abs_exit | +2,782 | +1.36% |
| snake_abs_conv | +1,975 | +0.99% |
| snake_abs | +1,969 | +0.99% |
| snake_abs_exit_conv | +1,881 | +0.92% |
| snake_anaconda | +1,839 | +0.96% |
| benchmark_smallcap | +1,648 | +0.81% |
| random_hold | +890 | +0.42% |
| benchmark | +207 | +0.09% |
| intraweek | +91 | +0.04% |
| oracle | +88 | +0.04% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -13 | -0.01% |
| intramonth | -15 | -0.01% |
| nifty_calls | -385 | -0.19% |
| gold | -1,397 | -0.83% |

Average per day so far: benchmark Rs +608, unified Rs +594, intramonth Rs +304, oracle Rs +288, random_hold Rs +260, intraweek Rs +178, snake_abs_exit_conv Rs +172, snake_abs_exit Rs +165, nifty_calls Rs +162, benchmark_smallcap Rs +120, snake_abs Rs +19, snake_abs_conv Rs +16, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -8, snake_viper_tick Rs -151, snake_anaconda Rs -173, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.