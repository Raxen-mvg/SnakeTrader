# Paper trading report

Updated 2026-12-01 13:04 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,057 | +13.03% | 0 | - | 236 |
| benchmark | 225,971 | +12.99% | 0 | - | 237 |
| intramonth | 213,136 | +6.57% | 0 | - | 235 |
| oracle | 212,020 | +6.01% | 0 | - | 233 |
| random_hold | 211,981 | +5.99% | 15 | 73% | 1,219 |
| intraweek | 209,004 | +4.50% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,327 | +3.66% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,959 | +3.48% | 3 | 67% | 385 |
| benchmark_smallcap | 204,573 | +2.29% | 0 | - | 237 |
| nifty_calls | 201,252 | +0.63% | 3 | 33% | 231 |
| snake_abs | 200,487 | +0.24% | 1 | 100% | 255 |
| snake_abs_conv | 200,293 | +0.15% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,941 | -0.53% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,268 | -2.87% | 16 | 44% | 2,768 |
| snake_anaconda | 192,337 | -3.83% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,835 | -16.08% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,427 (-5.29%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,328 | +1.63% |
| snake_viper_wild | +3,311 | +1.69% |
| snake_viper_tick | +3,275 | +1.72% |
| snake_abs_exit_conv | +1,776 | +0.87% |
| snake_abs | +1,639 | +0.82% |
| snake_abs_conv | +1,630 | +0.82% |
| random_hold | +1,442 | +0.69% |
| benchmark_smallcap | +1,435 | +0.71% |
| intraweek | +1,260 | +0.61% |
| snake_anaconda | +927 | +0.48% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -109 | -0.05% |
| intramonth | -264 | -0.12% |
| benchmark | -558 | -0.25% |
| gold | -559 | -0.33% |
| oracle | -577 | -0.27% |
| nifty_calls | -6,264 | -3.02% |

Average per day so far: unified Rs +592, benchmark Rs +590, intramonth Rs +299, oracle Rs +273, random_hold Rs +272, intraweek Rs +205, snake_abs_exit Rs +179, snake_abs_exit_conv Rs +170, benchmark_smallcap Rs +114, nifty_calls Rs +28, snake_abs Rs +12, snake_abs_conv Rs +7, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -29, snake_viper_tick Rs -174, snake_anaconda Rs -196, snake_nonews Rs -264, snake Rs -282, gold Rs -731

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.