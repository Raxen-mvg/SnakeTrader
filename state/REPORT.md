# Paper trading report

Updated 2026-12-07 12:37 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,203 | +14.10% | 0 | - | 236 |
| benchmark | 224,962 | +12.48% | 0 | - | 237 |
| intramonth | 216,751 | +8.38% | 0 | - | 235 |
| oracle | 216,641 | +8.32% | 0 | - | 233 |
| random_hold | 212,351 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,222 | +5.11% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,407 | +4.20% | 3 | 67% | 414 |
| intraweek | 207,272 | +3.64% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,259 | +2.13% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,587 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,403 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 196,541 | -1.73% | 19 | 42% | 3,269 |
| snake_anaconda | 192,350 | -3.83% | 3 | 33% | 374 |
| snake_viper_tick | 192,031 | -3.98% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,704 | -13.15% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,870 (-4.57%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,080 | +3.01% |
| oracle | +3,386 | +1.59% |
| random_hold | +1,383 | +0.66% |
| unified | +1,036 | +0.46% |
| intramonth | +663 | +0.31% |
| benchmark_smallcap | +471 | +0.23% |
| benchmark | +38 | +0.02% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -410 | -0.20% |
| snake_anaconda | -1,286 | -0.66% |
| snake_viper_tick | -1,618 | -0.84% |
| snake_viper_wild | -1,697 | -0.86% |
| snake_abs_conv | -2,001 | -0.99% |
| snake_abs | -2,005 | -0.99% |
| snake_abs_exit_conv | -2,214 | -1.05% |
| snake_abs_exit | -2,591 | -1.22% |

Average per day so far: unified Rs +588, benchmark Rs +520, intramonth Rs +349, oracle Rs +347, random_hold Rs +257, snake_abs_exit Rs +227, snake_abs_exit_conv Rs +187, intraweek Rs +151, benchmark_smallcap Rs +97, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_viper_wild Rs -86, snake_anaconda Rs -178, snake_viper_tick Rs -215, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -548

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.