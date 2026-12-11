# Paper trading report

Updated 2026-12-11 14:22 IST. Model picks as of 2026-12-09. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,522 | +13.26% | 0 | - | 237 |
| unified | 221,830 | +10.91% | 0 | - | 236 |
| oracle | 215,925 | +7.96% | 1 | 0% | 279 |
| random_hold | 212,805 | +6.40% | 16 | 69% | 1,247 |
| intramonth | 212,550 | +6.28% | 0 | - | 235 |
| snake_abs_exit | 210,950 | +5.47% | 2 | 50% | 345 |
| intraweek | 207,840 | +3.92% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,338 | +3.67% | 3 | 67% | 414 |
| benchmark_smallcap | 204,214 | +2.11% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,569 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,388 | -0.31% | 1 | 100% | 255 |
| snake_anaconda | 192,865 | -3.57% | 3 | 33% | 374 |
| snake_viper_wild | 190,604 | -4.70% | 19 | 42% | 3,269 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| snake_viper_tick | 186,197 | -6.90% | 18 | 39% | 3,056 |
| gold | 170,827 | -14.59% | 0 | - | 237 |

Combined allocator (virtual): Rs 188,583 (-5.71%).

Profit on 2026-12-11:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +1,563 | +0.83% |
| benchmark | +1,515 | +0.67% |
| snake_viper_tick | +1,499 | +0.81% |
| intraweek | +1,107 | +0.54% |
| random_hold | +254 | +0.12% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_exit | -367 | -0.17% |
| benchmark_smallcap | -415 | -0.20% |
| snake_abs_exit_conv | -786 | -0.38% |
| snake_anaconda | -871 | -0.45% |
| snake_abs | -871 | -0.43% |
| snake_abs_conv | -893 | -0.45% |
| oracle | -1,072 | -0.49% |
| gold | -2,548 | -1.47% |
| intramonth | -3,964 | -1.83% |
| unified | -4,117 | -1.82% |

Average per day so far: benchmark Rs +510, unified Rs +420, oracle Rs +306, random_hold Rs +246, intramonth Rs +241, snake_abs_exit Rs +223, intraweek Rs +151, snake_abs_exit_conv Rs +150, benchmark_smallcap Rs +88, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -12, snake_anaconda Rs -152, nifty_calls Rs -203, snake_viper_wild Rs -214, snake_nonews Rs -222, snake Rs -238, snake_viper_tick Rs -337, gold Rs -561

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.