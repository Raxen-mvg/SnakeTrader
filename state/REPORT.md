# Paper trading report

Updated 2026-12-09 14:19 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,576 | +14.29% | 0 | - | 236 |
| benchmark | 226,033 | +13.02% | 0 | - | 237 |
| intramonth | 217,576 | +8.79% | 0 | - | 235 |
| oracle | 216,356 | +8.18% | 1 | 0% | 279 |
| random_hold | 212,927 | +6.46% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,102 | +5.55% | 2 | 50% | 345 |
| intraweek | 208,275 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,974 | +3.99% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,743 | -0.63% | 1 | 100% | 255 |
| snake_abs_conv | 198,579 | -0.71% | 1 | 100% | 255 |
| snake_viper_wild | 195,901 | -2.05% | 19 | 42% | 3,269 |
| snake_anaconda | 191,911 | -4.04% | 3 | 33% | 374 |
| snake_viper_tick | 191,349 | -4.33% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,260 | -13.37% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,342 (-4.33%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,139 | +0.55% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +365 | +0.17% |
| snake_abs_exit_conv | +322 | +0.15% |
| snake_abs_conv | +211 | +0.11% |
| snake_abs | +183 | +0.09% |
| snake_abs_exit | +72 | +0.03% |
| intramonth | +40 | +0.02% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| unified | -224 | -0.10% |
| snake_viper_tick | -329 | -0.17% |
| snake_viper_wild | -359 | -0.18% |
| snake_anaconda | -372 | -0.19% |
| gold | -427 | -0.25% |
| benchmark | -689 | -0.30% |
| oracle | -1,138 | -0.52% |

Average per day so far: unified Rs +572, benchmark Rs +521, intramonth Rs +352, oracle Rs +327, random_hold Rs +259, snake_abs_exit Rs +236, snake_abs_exit_conv Rs +170, intraweek Rs +166, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -26, snake_abs_conv Rs -30, snake_viper_wild Rs -98, snake_anaconda Rs -180, nifty_calls Rs -211, snake_viper_tick Rs -222, snake_nonews Rs -231, snake Rs -248, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.