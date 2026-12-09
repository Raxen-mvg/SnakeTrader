# Paper trading report

Updated 2026-12-09 12:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,640 | +14.32% | 0 | - | 236 |
| benchmark | 226,507 | +13.25% | 0 | - | 237 |
| intramonth | 217,476 | +8.74% | 0 | - | 235 |
| oracle | 216,137 | +8.07% | 1 | 0% | 279 |
| random_hold | 213,164 | +6.58% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,541 | +5.27% | 2 | 50% | 345 |
| intraweek | 208,381 | +4.19% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,121 | +3.56% | 3 | 67% | 414 |
| benchmark_smallcap | 205,918 | +2.96% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,136 | -0.93% | 1 | 100% | 255 |
| snake_abs_conv | 197,942 | -1.03% | 1 | 100% | 255 |
| snake_viper_wild | 194,538 | -2.73% | 19 | 42% | 3,269 |
| snake_anaconda | 191,168 | -4.42% | 3 | 33% | 374 |
| snake_viper_tick | 190,014 | -4.99% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,570 | -13.71% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,323 (-4.34%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,245 | +0.60% |
| benchmark_smallcap | +1,031 | +0.50% |
| random_hold | +602 | +0.28% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -61 | -0.03% |
| unified | -160 | -0.07% |
| benchmark | -214 | -0.09% |
| snake_abs | -424 | -0.21% |
| snake_abs_conv | -426 | -0.21% |
| snake_abs_exit | -489 | -0.23% |
| snake_abs_exit_conv | -531 | -0.26% |
| snake_anaconda | -1,115 | -0.58% |
| gold | -1,118 | -0.64% |
| oracle | -1,357 | -0.62% |
| snake_viper_tick | -1,664 | -0.87% |
| snake_viper_wild | -1,721 | -0.88% |

Average per day so far: unified Rs +573, benchmark Rs +530, intramonth Rs +350, oracle Rs +323, random_hold Rs +263, snake_abs_exit Rs +224, intraweek Rs +168, snake_abs_exit_conv Rs +152, benchmark_smallcap Rs +129, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -39, snake_abs_conv Rs -44, snake_viper_wild Rs -130, snake_anaconda Rs -196, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -256, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.