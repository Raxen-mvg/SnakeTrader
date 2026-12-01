# Paper trading report

Updated 2026-12-01 14:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,358 | +13.68% | 0 | - | 236 |
| benchmark | 226,721 | +13.36% | 0 | - | 237 |
| intramonth | 214,428 | +7.21% | 0 | - | 235 |
| oracle | 212,738 | +6.37% | 0 | - | 233 |
| random_hold | 212,007 | +6.00% | 15 | 73% | 1,219 |
| intraweek | 209,075 | +4.54% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,551 | +3.78% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,941 | +3.47% | 3 | 67% | 385 |
| benchmark_smallcap | 204,865 | +2.43% | 0 | - | 237 |
| nifty_calls | 204,516 | +2.26% | 3 | 33% | 231 |
| snake_abs | 200,592 | +0.30% | 1 | 100% | 255 |
| snake_abs_conv | 200,390 | +0.20% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,819 | -0.09% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,108 | -2.45% | 16 | 44% | 2,768 |
| snake_anaconda | 192,339 | -3.83% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,822 | -15.59% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,273 (-4.86%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,189 | +2.14% |
| snake_viper_tick | +4,115 | +2.15% |
| snake_abs_exit | +3,552 | +1.74% |
| snake_abs_exit_conv | +1,758 | +0.86% |
| snake_abs | +1,744 | +0.88% |
| snake_abs_conv | +1,728 | +0.87% |
| benchmark_smallcap | +1,726 | +0.85% |
| random_hold | +1,468 | +0.70% |
| intraweek | +1,332 | +0.64% |
| unified | +1,192 | +0.53% |
| intramonth | +1,028 | +0.48% |
| snake_anaconda | +929 | +0.48% |
| gold | +427 | +0.25% |
| benchmark | +191 | +0.08% |
| oracle | +142 | +0.07% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -3,000 | -1.45% |

Average per day so far: unified Rs +622, benchmark Rs +607, intramonth Rs +328, oracle Rs +290, random_hold Rs +273, intraweek Rs +206, snake_abs_exit Rs +184, snake_abs_exit_conv Rs +169, benchmark_smallcap Rs +122, nifty_calls Rs +103, snake_abs Rs +14, snake_abs_conv Rs +10, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -5, snake_viper_tick Rs -148, snake_anaconda Rs -196, snake_nonews Rs -264, snake Rs -282, gold Rs -709

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.