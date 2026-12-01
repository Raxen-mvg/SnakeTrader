# Paper trading report

Updated 2026-12-01 15:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,192 | +13.60% | 0 | - | 236 |
| benchmark | 226,836 | +13.42% | 0 | - | 237 |
| intramonth | 214,325 | +7.16% | 0 | - | 235 |
| oracle | 212,985 | +6.49% | 0 | - | 233 |
| random_hold | 211,857 | +5.93% | 15 | 73% | 1,219 |
| intraweek | 208,860 | +4.43% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,007 | +4.00% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,180 | +3.59% | 3 | 67% | 385 |
| nifty_calls | 205,242 | +2.62% | 3 | 33% | 231 |
| benchmark_smallcap | 204,865 | +2.43% | 0 | - | 237 |
| snake_abs | 200,824 | +0.41% | 1 | 100% | 255 |
| snake_abs_conv | 200,622 | +0.31% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,862 | -0.07% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,147 | -2.43% | 16 | 44% | 2,768 |
| snake_anaconda | 192,492 | -3.75% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,920 | -15.54% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,309 (-4.85%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,232 | +2.16% |
| snake_viper_tick | +4,154 | +2.17% |
| snake_abs_exit | +4,008 | +1.97% |
| snake_abs_exit_conv | +1,998 | +0.97% |
| snake_abs | +1,977 | +0.99% |
| snake_abs_conv | +1,959 | +0.99% |
| benchmark_smallcap | +1,726 | +0.85% |
| random_hold | +1,317 | +0.63% |
| intraweek | +1,117 | +0.54% |
| snake_anaconda | +1,082 | +0.56% |
| unified | +1,026 | +0.45% |
| intramonth | +925 | +0.43% |
| gold | +526 | +0.31% |
| oracle | +389 | +0.18% |
| benchmark | +306 | +0.14% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -2,275 | -1.10% |

Average per day so far: unified Rs +618, benchmark Rs +610, intramonth Rs +326, oracle Rs +295, random_hold Rs +269, intraweek Rs +201, snake_abs_exit Rs +195, snake_abs_exit_conv Rs +175, benchmark_smallcap Rs +122, nifty_calls Rs +119, snake_abs Rs +20, snake_abs_conv Rs +15, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -4, snake_viper_tick Rs -147, snake_anaconda Rs -193, snake_nonews Rs -264, snake Rs -282, gold Rs -706

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.