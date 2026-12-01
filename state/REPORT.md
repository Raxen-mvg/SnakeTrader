# Paper trading report

Updated 2026-12-01 15:16 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 227,058 | +13.53% | 0 | - | 237 |
| unified | 226,739 | +13.37% | 0 | - | 236 |
| intramonth | 213,855 | +6.93% | 0 | - | 235 |
| oracle | 212,883 | +6.44% | 0 | - | 233 |
| random_hold | 211,931 | +5.97% | 15 | 73% | 1,219 |
| intraweek | 208,475 | +4.24% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,014 | +4.01% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,213 | +3.61% | 3 | 67% | 385 |
| nifty_calls | 206,084 | +3.04% | 3 | 33% | 231 |
| benchmark_smallcap | 205,156 | +2.58% | 0 | - | 237 |
| snake_abs | 200,912 | +0.46% | 1 | 100% | 255 |
| snake_abs_conv | 200,707 | +0.35% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,949 | -0.03% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,232 | -2.38% | 16 | 44% | 2,768 |
| snake_anaconda | 192,511 | -3.74% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,822 | -15.59% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,226 (-4.89%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,318 | +2.21% |
| snake_viper_tick | +4,239 | +2.22% |
| snake_abs_exit | +4,015 | +1.97% |
| snake_abs | +2,064 | +1.04% |
| snake_abs_conv | +2,044 | +1.03% |
| snake_abs_exit_conv | +2,030 | +0.99% |
| benchmark_smallcap | +2,018 | +0.99% |
| random_hold | +1,392 | +0.66% |
| snake_anaconda | +1,101 | +0.57% |
| intraweek | +732 | +0.35% |
| unified | +573 | +0.25% |
| benchmark | +528 | +0.23% |
| intramonth | +456 | +0.21% |
| gold | +427 | +0.25% |
| oracle | +287 | +0.14% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,432 | -0.69% |

Average per day so far: benchmark Rs +615, unified Rs +608, intramonth Rs +315, oracle Rs +293, random_hold Rs +271, snake_abs_exit Rs +195, intraweek Rs +193, snake_abs_exit_conv Rs +176, nifty_calls Rs +138, benchmark_smallcap Rs +129, snake_abs Rs +22, snake_abs_conv Rs +17, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -1, snake_viper_tick Rs -144, snake_anaconda Rs -192, snake_nonews Rs -264, snake Rs -282, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.