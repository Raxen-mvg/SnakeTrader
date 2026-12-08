# Paper trading report

Updated 2026-12-08 13:34 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,837 | +14.42% | 0 | - | 236 |
| benchmark | 227,203 | +13.60% | 0 | - | 237 |
| oracle | 217,819 | +8.91% | 0 | - | 233 |
| intramonth | 217,439 | +8.72% | 0 | - | 235 |
| random_hold | 212,410 | +6.21% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,643 | +5.32% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,332 | +3.67% | 3 | 67% | 414 |
| intraweek | 206,935 | +3.47% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,436 | +2.72% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,158 | -0.92% | 1 | 100% | 255 |
| snake_abs_conv | 197,957 | -1.02% | 1 | 100% | 255 |
| snake_viper_wild | 197,879 | -1.06% | 19 | 42% | 3,269 |
| snake_viper_tick | 193,252 | -3.37% | 18 | 39% | 3,056 |
| snake_anaconda | 191,721 | -4.14% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,984 | -13.01% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,506 (-4.25%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,392 | +0.62% |
| snake_viper_wild | +1,272 | +0.65% |
| snake_viper_tick | +1,190 | +0.62% |
| benchmark_smallcap | +919 | +0.45% |
| oracle | +565 | +0.26% |
| intramonth | +309 | +0.14% |
| unified | +230 | +0.10% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_abs_exit | -122 | -0.06% |
| gold | -460 | -0.26% |
| random_hold | -504 | -0.24% |
| snake_anaconda | -527 | -0.27% |
| intraweek | -616 | -0.30% |
| snake_abs | -847 | -0.42% |
| snake_abs_conv | -856 | -0.43% |
| snake_abs_exit_conv | -1,063 | -0.51% |

Average per day so far: unified Rs +589, benchmark Rs +555, oracle Rs +364, intramonth Rs +356, random_hold Rs +253, snake_abs_exit Rs +231, snake_abs_exit_conv Rs +159, intraweek Rs +142, benchmark_smallcap Rs +121, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -39, snake_abs_conv Rs -44, snake_viper_wild Rs -52, snake_viper_tick Rs -178, snake_anaconda Rs -188, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -531

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.