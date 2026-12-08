# Paper trading report

Updated 2026-12-08 14:49 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,747 | +14.37% | 0 | - | 236 |
| benchmark | 227,111 | +13.56% | 0 | - | 237 |
| oracle | 217,490 | +8.74% | 0 | - | 233 |
| intramonth | 217,404 | +8.70% | 0 | - | 235 |
| random_hold | 212,312 | +6.16% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,344 | +5.67% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,579 | +3.79% | 3 | 67% | 414 |
| intraweek | 206,996 | +3.50% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,044 | +2.52% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,550 | -0.72% | 1 | 100% | 255 |
| snake_abs_conv | 198,363 | -0.82% | 1 | 100% | 255 |
| snake_viper_wild | 195,960 | -2.02% | 19 | 42% | 3,269 |
| snake_anaconda | 192,377 | -3.81% | 3 | 33% | 374 |
| snake_viper_tick | 191,370 | -4.32% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,523 | -13.24% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,352 (-4.32%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,300 | +0.58% |
| snake_abs_exit | +578 | +0.27% |
| benchmark_smallcap | +527 | +0.26% |
| intramonth | +275 | +0.13% |
| oracle | +236 | +0.11% |
| unified | +140 | +0.06% |
| snake_anaconda | +129 | +0.07% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_conv | -450 | -0.23% |
| snake_abs | -455 | -0.23% |
| intraweek | -554 | -0.27% |
| random_hold | -601 | -0.28% |
| snake_viper_wild | -647 | -0.33% |
| snake_viper_tick | -693 | -0.36% |
| snake_abs_exit_conv | -816 | -0.39% |
| gold | -921 | -0.53% |

Average per day so far: unified Rs +587, benchmark Rs +553, oracle Rs +357, intramonth Rs +355, random_hold Rs +251, snake_abs_exit Rs +247, snake_abs_exit_conv Rs +165, intraweek Rs +143, benchmark_smallcap Rs +112, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -31, snake_abs_conv Rs -36, snake_viper_wild Rs -99, snake_anaconda Rs -173, nifty_calls Rs -215, snake_viper_tick Rs -227, snake_nonews Rs -236, snake Rs -253, gold Rs -540

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.