# Paper trading report

Updated 2026-12-08 15:13 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 229,200 | +14.60% | 0 | - | 236 |
| benchmark | 226,729 | +13.36% | 0 | - | 237 |
| intramonth | 217,857 | +8.93% | 0 | - | 235 |
| oracle | 217,540 | +8.77% | 1 | 0% | 279 |
| random_hold | 212,615 | +6.31% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,083 | +5.54% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,383 | +3.69% | 3 | 67% | 414 |
| intraweek | 206,830 | +3.42% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,921 | +2.46% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,512 | -0.74% | 1 | 100% | 255 |
| snake_abs_conv | 198,318 | -0.84% | 1 | 100% | 255 |
| snake_viper_wild | 195,759 | -2.12% | 19 | 42% | 3,269 |
| snake_anaconda | 192,228 | -3.89% | 3 | 33% | 374 |
| snake_viper_tick | 191,179 | -4.41% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,688 | -13.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,578 (-4.21%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +918 | +0.41% |
| intramonth | +727 | +0.34% |
| unified | +593 | +0.26% |
| benchmark_smallcap | +404 | +0.20% |
| snake_abs_exit | +317 | +0.15% |
| oracle | +286 | +0.13% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_anaconda | -20 | -0.01% |
| random_hold | -298 | -0.14% |
| snake_abs | -493 | -0.25% |
| snake_abs_conv | -495 | -0.25% |
| intraweek | -721 | -0.35% |
| gold | -756 | -0.43% |
| snake_viper_wild | -847 | -0.43% |
| snake_viper_tick | -884 | -0.46% |
| snake_abs_exit_conv | -1,012 | -0.49% |

Average per day so far: unified Rs +596, benchmark Rs +545, intramonth Rs +364, oracle Rs +358, random_hold Rs +257, snake_abs_exit Rs +241, snake_abs_exit_conv Rs +161, intraweek Rs +139, benchmark_smallcap Rs +109, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -32, snake_abs_conv Rs -37, snake_viper_wild Rs -103, snake_anaconda Rs -177, nifty_calls Rs -215, snake_viper_tick Rs -232, snake_nonews Rs -236, snake Rs -253, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.