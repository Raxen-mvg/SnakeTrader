# Paper trading report

Updated 2026-12-08 15:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 229,026 | +14.51% | 0 | - | 236 |
| benchmark | 226,859 | +13.43% | 0 | - | 237 |
| intramonth | 217,797 | +8.90% | 0 | - | 235 |
| oracle | 217,572 | +8.79% | 1 | 0% | 279 |
| random_hold | 212,417 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,389 | +5.69% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,885 | +3.94% | 3 | 67% | 414 |
| intraweek | 206,815 | +3.41% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,988 | +2.49% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,765 | -0.62% | 1 | 100% | 255 |
| snake_abs_conv | 198,574 | -0.71% | 1 | 100% | 255 |
| snake_viper_wild | 196,337 | -1.83% | 19 | 42% | 3,269 |
| snake_anaconda | 192,468 | -3.77% | 3 | 33% | 374 |
| snake_viper_tick | 191,746 | -4.13% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,803 | -13.10% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,513 (-4.24%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,048 | +0.46% |
| intramonth | +667 | +0.31% |
| snake_abs_exit | +623 | +0.30% |
| benchmark_smallcap | +471 | +0.23% |
| unified | +419 | +0.18% |
| oracle | +318 | +0.15% |
| snake_anaconda | +219 | +0.11% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -238 | -0.12% |
| snake_abs | -239 | -0.12% |
| snake_viper_wild | -269 | -0.14% |
| snake_viper_tick | -317 | -0.17% |
| random_hold | -496 | -0.23% |
| snake_abs_exit_conv | -510 | -0.24% |
| gold | -641 | -0.37% |
| intraweek | -735 | -0.35% |

Average per day so far: unified Rs +592, benchmark Rs +548, intramonth Rs +363, oracle Rs +359, random_hold Rs +253, snake_abs_exit Rs +248, snake_abs_exit_conv Rs +171, intraweek Rs +139, benchmark_smallcap Rs +111, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -31, snake_viper_wild Rs -89, snake_anaconda Rs -171, nifty_calls Rs -215, snake_viper_tick Rs -217, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.