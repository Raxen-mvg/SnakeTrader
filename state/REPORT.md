# Paper trading report

Updated 2026-12-09 12:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,711 | +14.36% | 0 | - | 236 |
| benchmark | 226,637 | +13.32% | 0 | - | 237 |
| intramonth | 217,493 | +8.75% | 0 | - | 235 |
| oracle | 216,276 | +8.14% | 1 | 0% | 279 |
| random_hold | 213,188 | +6.59% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,416 | +5.71% | 2 | 50% | 345 |
| intraweek | 208,272 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,909 | +3.95% | 3 | 67% | 414 |
| benchmark_smallcap | 205,851 | +2.93% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,860 | -0.57% | 1 | 100% | 255 |
| snake_abs_conv | 198,673 | -0.66% | 1 | 100% | 255 |
| snake_viper_wild | 194,747 | -2.63% | 19 | 42% | 3,269 |
| snake_anaconda | 191,909 | -4.05% | 3 | 33% | 374 |
| snake_viper_tick | 190,212 | -4.89% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 172,323 | -13.84% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,382 (-4.31%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,135 | +0.55% |
| benchmark_smallcap | +964 | +0.47% |
| random_hold | +626 | +0.29% |
| snake_abs_exit | +386 | +0.18% |
| snake_abs_conv | +304 | +0.15% |
| snake_abs | +300 | +0.15% |
| snake_abs_exit_conv | +257 | +0.12% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| intramonth | -43 | -0.02% |
| benchmark | -84 | -0.04% |
| unified | -90 | -0.04% |
| snake_anaconda | -374 | -0.20% |
| oracle | -1,218 | -0.56% |
| gold | -1,365 | -0.79% |
| snake_viper_tick | -1,466 | -0.77% |
| snake_viper_wild | -1,513 | -0.77% |

Average per day so far: unified Rs +574, benchmark Rs +533, intramonth Rs +350, oracle Rs +326, random_hold Rs +264, snake_abs_exit Rs +243, snake_abs_exit_conv Rs +168, intraweek Rs +165, benchmark_smallcap Rs +127, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -24, snake_abs_conv Rs -28, snake_viper_wild Rs -125, snake_anaconda Rs -180, nifty_calls Rs -211, snake_nonews Rs -231, snake Rs -248, snake_viper_tick Rs -251, gold Rs -554

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.