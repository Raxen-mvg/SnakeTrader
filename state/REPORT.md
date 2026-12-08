# Paper trading report

Updated 2026-12-08 13:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,846 | +14.42% | 0 | - | 236 |
| benchmark | 227,203 | +13.60% | 0 | - | 237 |
| oracle | 217,541 | +8.77% | 0 | - | 233 |
| intramonth | 217,490 | +8.74% | 0 | - | 235 |
| random_hold | 212,318 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,338 | +5.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,109 | +4.05% | 3 | 67% | 414 |
| intraweek | 206,898 | +3.45% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,335 | +2.67% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,892 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,697 | -0.65% | 1 | 100% | 255 |
| snake_viper_wild | 197,767 | -1.12% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,147 | -3.43% | 18 | 39% | 3,056 |
| snake_anaconda | 192,369 | -3.82% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,918 | -13.04% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,434 (-4.28%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,392 | +0.62% |
| snake_viper_wild | +1,160 | +0.59% |
| snake_viper_tick | +1,084 | +0.56% |
| benchmark_smallcap | +818 | +0.40% |
| snake_abs_exit | +573 | +0.27% |
| intramonth | +360 | +0.17% |
| oracle | +287 | +0.13% |
| unified | +239 | +0.10% |
| snake_anaconda | +120 | +0.06% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs | -113 | -0.06% |
| snake_abs_conv | -116 | -0.06% |
| snake_abs_exit_conv | -286 | -0.14% |
| gold | -526 | -0.30% |
| random_hold | -595 | -0.28% |
| intraweek | -652 | -0.31% |

Average per day so far: unified Rs +589, benchmark Rs +555, oracle Rs +358, intramonth Rs +357, random_hold Rs +251, snake_abs_exit Rs +246, snake_abs_exit_conv Rs +176, intraweek Rs +141, benchmark_smallcap Rs +119, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -24, snake_abs_conv Rs -28, snake_viper_wild Rs -54, snake_anaconda Rs -173, snake_viper_tick Rs -180, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -532

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.