# Paper trading report

Updated 2026-12-09 14:13 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,513 | +14.26% | 0 | - | 236 |
| benchmark | 226,079 | +13.04% | 0 | - | 237 |
| intramonth | 217,426 | +8.71% | 0 | - | 235 |
| oracle | 216,044 | +8.02% | 1 | 0% | 279 |
| random_hold | 213,086 | +6.54% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,687 | +5.34% | 2 | 50% | 345 |
| intraweek | 208,425 | +4.21% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,274 | +3.64% | 3 | 67% | 414 |
| benchmark_smallcap | 205,829 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,387 | -0.81% | 1 | 100% | 255 |
| snake_abs_conv | 198,221 | -0.89% | 1 | 100% | 255 |
| snake_viper_wild | 194,958 | -2.52% | 19 | 42% | 3,269 |
| snake_anaconda | 191,365 | -4.32% | 3 | 33% | 374 |
| snake_viper_tick | 190,423 | -4.79% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,211 | -13.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,254 (-4.37%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,288 | +0.62% |
| benchmark_smallcap | +942 | +0.46% |
| random_hold | +524 | +0.25% |
| gold_trend | +0 | +0.00% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -111 | -0.05% |
| snake_abs_conv | -148 | -0.07% |
| snake_abs | -173 | -0.09% |
| unified | -287 | -0.12% |
| snake_abs_exit | -343 | -0.16% |
| snake_abs_exit_conv | -378 | -0.18% |
| gold | -477 | -0.27% |
| benchmark | -643 | -0.28% |
| snake_anaconda | -918 | -0.48% |
| snake_viper_tick | -1,254 | -0.65% |
| snake_viper_wild | -1,302 | -0.66% |
| oracle | -1,450 | -0.67% |

Average per day so far: unified Rs +570, benchmark Rs +522, intramonth Rs +349, oracle Rs +321, random_hold Rs +262, snake_abs_exit Rs +227, intraweek Rs +168, snake_abs_exit_conv Rs +155, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -34, snake_abs_conv Rs -38, snake_viper_wild Rs -120, snake_anaconda Rs -192, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -246, snake Rs -248, gold Rs -536

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.