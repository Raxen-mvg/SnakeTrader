# Paper trading report

Updated 2026-12-09 14:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,382 | +14.19% | 0 | - | 236 |
| benchmark | 226,124 | +13.06% | 0 | - | 237 |
| intramonth | 217,022 | +8.51% | 0 | - | 235 |
| oracle | 215,889 | +7.94% | 1 | 0% | 279 |
| random_hold | 213,083 | +6.54% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,617 | +5.31% | 2 | 50% | 345 |
| intraweek | 208,333 | +4.17% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,540 | +3.77% | 3 | 67% | 414 |
| benchmark_smallcap | 205,862 | +2.93% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,282 | -0.86% | 1 | 100% | 255 |
| snake_abs_conv | 198,116 | -0.94% | 1 | 100% | 255 |
| snake_viper_wild | 196,198 | -1.90% | 19 | 42% | 3,269 |
| snake_viper_tick | 191,640 | -4.18% | 18 | 39% | 3,056 |
| snake_anaconda | 191,262 | -4.37% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,129 | -13.44% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,137 (-4.43%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,197 | +0.58% |
| benchmark_smallcap | +975 | +0.48% |
| random_hold | +521 | +0.24% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_viper_tick | -38 | -0.02% |
| snake_viper_wild | -62 | -0.03% |
| snake_abs_exit_conv | -111 | -0.05% |
| snake_abs_conv | -252 | -0.13% |
| snake_abs | -278 | -0.14% |
| snake_abs_exit | -413 | -0.20% |
| unified | -418 | -0.18% |
| intramonth | -514 | -0.24% |
| gold | -559 | -0.32% |
| benchmark | -597 | -0.26% |
| snake_anaconda | -1,021 | -0.53% |
| oracle | -1,605 | -0.74% |

Average per day so far: unified Rs +568, benchmark Rs +522, intramonth Rs +340, oracle Rs +318, random_hold Rs +262, snake_abs_exit Rs +226, intraweek Rs +167, snake_abs_exit_conv Rs +160, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -36, snake_abs_conv Rs -40, snake_viper_wild Rs -91, snake_anaconda Rs -194, nifty_calls Rs -211, snake_viper_tick Rs -214, snake_nonews Rs -231, snake Rs -248, gold Rs -537

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.