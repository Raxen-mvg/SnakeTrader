# Paper trading report

Updated 2026-12-04 15:04 IST. Model picks as of 2026-12-02. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 227,165 | +13.58% | 0 | - | 236 |
| benchmark | 224,908 | +12.45% | 0 | - | 237 |
| intramonth | 216,206 | +8.10% | 0 | - | 235 |
| oracle | 212,987 | +6.49% | 0 | - | 233 |
| snake_abs_exit | 212,869 | +6.43% | 2 | 50% | 345 |
| random_hold | 210,749 | +5.37% | 15 | 73% | 1,219 |
| snake_abs_exit_conv | 210,431 | +5.21% | 3 | 67% | 414 |
| intraweek | 207,648 | +3.82% | 45 | 51% | 4,937 |
| benchmark_smallcap | 203,643 | +1.82% | 0 | - | 237 |
| snake_abs | 201,826 | +0.91% | 1 | 100% | 255 |
| snake_abs_conv | 201,639 | +0.82% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 197,113 | -1.44% | 19 | 42% | 3,269 |
| snake_anaconda | 193,700 | -3.15% | 3 | 33% | 374 |
| snake_viper_tick | 192,550 | -3.73% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,641 | -15.68% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,534 (-5.23%).

Profit on 2026-12-04:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +4,554 | +2.19% |
| snake_abs_exit_conv | +2,995 | +1.44% |
| snake_anaconda | +1,812 | +0.94% |
| snake_abs_conv | +1,668 | +0.83% |
| snake_abs | +1,651 | +0.82% |
| oracle | +997 | +0.47% |
| benchmark | +949 | +0.42% |
| unified | +323 | +0.14% |
| intramonth | +179 | +0.08% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -155 | -0.07% |
| random_hold | -203 | -0.10% |
| benchmark_smallcap | -661 | -0.32% |
| gold | -1,743 | -1.02% |
| nifty_calls | -2,329 | -1.21% |
| snake_viper_tick | -4,979 | -2.52% |
| snake_viper_wild | -5,154 | -2.55% |

Average per day so far: unified Rs +578, benchmark Rs +530, intramonth Rs +345, snake_abs_exit Rs +292, oracle Rs +276, snake_abs_exit_conv Rs +237, random_hold Rs +229, intraweek Rs +163, benchmark_smallcap Rs +85, snake_abs Rs +41, snake_abs_conv Rs +37, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_wild Rs -74, snake_anaconda Rs -150, snake_viper_tick Rs -207, nifty_calls Rs -224, snake_nonews Rs -246, snake Rs -264, gold Rs -667

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.