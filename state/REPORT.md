# Paper trading report

Updated 2026-12-08 15:04 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 229,207 | +14.60% | 0 | - | 236 |
| benchmark | 226,744 | +13.37% | 0 | - | 237 |
| intramonth | 217,902 | +8.95% | 0 | - | 235 |
| oracle | 217,543 | +8.77% | 1 | 0% | 279 |
| random_hold | 212,416 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,213 | +5.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,737 | +3.87% | 3 | 67% | 414 |
| intraweek | 206,727 | +3.36% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,977 | +2.49% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,617 | -0.69% | 1 | 100% | 255 |
| snake_abs_conv | 198,426 | -0.79% | 1 | 100% | 255 |
| snake_viper_wild | 196,100 | -1.95% | 19 | 42% | 3,269 |
| snake_anaconda | 192,323 | -3.84% | 3 | 33% | 374 |
| snake_viper_tick | 191,517 | -4.24% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,770 | -13.12% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,564 (-4.22%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +933 | +0.41% |
| intramonth | +772 | +0.36% |
| unified | +601 | +0.26% |
| benchmark_smallcap | +460 | +0.23% |
| snake_abs_exit | +448 | +0.21% |
| oracle | +290 | +0.13% |
| snake_anaconda | +74 | +0.04% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -387 | -0.20% |
| snake_abs | -388 | -0.20% |
| random_hold | -497 | -0.23% |
| snake_viper_wild | -507 | -0.26% |
| snake_viper_tick | -546 | -0.28% |
| snake_abs_exit_conv | -658 | -0.32% |
| gold | -674 | -0.39% |
| intraweek | -823 | -0.40% |

Average per day so far: unified Rs +596, benchmark Rs +546, intramonth Rs +365, oracle Rs +358, random_hold Rs +253, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +168, intraweek Rs +137, benchmark_smallcap Rs +111, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -95, snake_anaconda Rs -174, nifty_calls Rs -215, snake_viper_tick Rs -223, snake_nonews Rs -236, snake Rs -253, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.