# Paper trading report

Updated 2026-12-08 15:10 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 229,346 | +14.67% | 0 | - | 236 |
| benchmark | 226,866 | +13.43% | 0 | - | 237 |
| intramonth | 218,031 | +9.02% | 0 | - | 235 |
| oracle | 217,626 | +8.81% | 1 | 0% | 279 |
| random_hold | 212,531 | +6.26% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,107 | +5.55% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,392 | +3.70% | 3 | 67% | 414 |
| intraweek | 206,788 | +3.39% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,921 | +2.46% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,517 | -0.74% | 1 | 100% | 255 |
| snake_abs_conv | 198,324 | -0.84% | 1 | 100% | 255 |
| snake_viper_wild | 195,498 | -2.25% | 19 | 42% | 3,269 |
| snake_anaconda | 192,217 | -3.89% | 3 | 33% | 374 |
| snake_viper_tick | 190,923 | -4.54% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,704 | -13.15% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,647 (-4.18%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,056 | +0.47% |
| intramonth | +901 | +0.41% |
| unified | +739 | +0.32% |
| benchmark_smallcap | +404 | +0.20% |
| oracle | +372 | +0.17% |
| snake_abs_exit | +342 | +0.16% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_anaconda | -31 | -0.02% |
| random_hold | -383 | -0.18% |
| snake_abs | -487 | -0.24% |
| snake_abs_conv | -489 | -0.25% |
| gold | -740 | -0.42% |
| intraweek | -763 | -0.37% |
| snake_abs_exit_conv | -1,003 | -0.48% |
| snake_viper_wild | -1,109 | -0.56% |
| snake_viper_tick | -1,140 | -0.59% |

Average per day so far: unified Rs +599, benchmark Rs +548, intramonth Rs +368, oracle Rs +360, random_hold Rs +256, snake_abs_exit Rs +241, snake_abs_exit_conv Rs +161, intraweek Rs +139, benchmark_smallcap Rs +109, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -32, snake_abs_conv Rs -36, snake_viper_wild Rs -110, snake_anaconda Rs -177, nifty_calls Rs -215, snake_nonews Rs -236, snake_viper_tick Rs -239, snake Rs -253, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.