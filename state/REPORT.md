# Paper trading report

Updated 2026-12-09 14:46 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,586 | +14.29% | 0 | - | 236 |
| benchmark | 226,499 | +13.25% | 0 | - | 237 |
| intramonth | 217,550 | +8.78% | 0 | - | 235 |
| oracle | 216,834 | +8.42% | 1 | 0% | 279 |
| random_hold | 212,976 | +6.49% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,299 | +5.65% | 2 | 50% | 345 |
| intraweek | 208,474 | +4.24% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,452 | +3.73% | 3 | 67% | 414 |
| benchmark_smallcap | 206,008 | +3.00% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,391 | -0.30% | 1 | 100% | 255 |
| snake_abs_conv | 199,224 | -0.39% | 1 | 100% | 255 |
| snake_viper_wild | 194,035 | -2.98% | 19 | 42% | 3,269 |
| snake_anaconda | 192,184 | -3.91% | 3 | 33% | 374 |
| snake_viper_tick | 189,509 | -5.25% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,622 | -13.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,447 (-4.28%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,337 | +0.65% |
| benchmark_smallcap | +1,121 | +0.55% |
| snake_abs_conv | +856 | +0.43% |
| snake_abs | +831 | +0.42% |
| random_hold | +414 | +0.20% |
| snake_abs_exit | +269 | +0.13% |
| intramonth | +14 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold | -66 | -0.04% |
| snake_anaconda | -99 | -0.05% |
| snake_abs_exit_conv | -199 | -0.10% |
| unified | -214 | -0.09% |
| benchmark | -222 | -0.10% |
| oracle | -659 | -0.30% |
| snake_viper_tick | -2,169 | -1.13% |
| snake_viper_wild | -2,224 | -1.13% |

Average per day so far: unified Rs +572, benchmark Rs +530, intramonth Rs +351, oracle Rs +337, random_hold Rs +260, snake_abs_exit Rs +240, intraweek Rs +169, snake_abs_exit_conv Rs +159, benchmark_smallcap Rs +131, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -13, snake_abs_conv Rs -17, snake_viper_wild Rs -142, snake_anaconda Rs -174, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -269, gold Rs -528

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.