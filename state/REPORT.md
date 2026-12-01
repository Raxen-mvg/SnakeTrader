# Paper trading report

Updated 2026-12-01 15:22 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,813 | +13.41% | 0 | - | 237 |
| unified | 226,699 | +13.35% | 0 | - | 236 |
| intramonth | 213,847 | +6.92% | 0 | - | 235 |
| oracle | 212,682 | +6.34% | 0 | - | 233 |
| random_hold | 212,417 | +6.21% | 15 | 73% | 1,219 |
| intraweek | 208,610 | +4.30% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,995 | +4.00% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,314 | +3.66% | 3 | 67% | 385 |
| nifty_calls | 206,084 | +3.04% | 3 | 33% | 231 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| snake_abs | 201,154 | +0.58% | 1 | 100% | 255 |
| snake_abs_conv | 200,950 | +0.47% | 1 | 100% | 255 |
| snake_viper_wild | 200,078 | +0.04% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,358 | -2.32% | 16 | 44% | 2,768 |
| snake_anaconda | 192,686 | -3.66% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,559 | -15.72% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,271 (-4.86%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,448 | +2.27% |
| snake_viper_tick | +4,366 | +2.29% |
| snake_abs_exit | +3,996 | +1.96% |
| snake_abs | +2,307 | +1.16% |
| snake_abs_conv | +2,287 | +1.15% |
| snake_abs_exit_conv | +2,131 | +1.04% |
| benchmark_smallcap | +2,130 | +1.05% |
| random_hold | +1,878 | +0.89% |
| snake_anaconda | +1,276 | +0.67% |
| intraweek | +867 | +0.42% |
| unified | +533 | +0.24% |
| intramonth | +447 | +0.21% |
| benchmark | +283 | +0.12% |
| gold | +164 | +0.10% |
| oracle | +85 | +0.04% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,432 | -0.69% |

Average per day so far: benchmark Rs +609, unified Rs +607, intramonth Rs +315, oracle Rs +288, random_hold Rs +282, intraweek Rs +196, snake_abs_exit Rs +195, snake_abs_exit_conv Rs +178, nifty_calls Rs +138, benchmark_smallcap Rs +132, snake_abs Rs +27, snake_abs_conv Rs +23, snake_viper_wild Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -141, snake_anaconda Rs -188, snake_nonews Rs -264, snake Rs -282, gold Rs -715

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.