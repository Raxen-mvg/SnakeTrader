# Paper trading report

Updated 2026-12-08 14:25 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,971 | +14.48% | 0 | - | 236 |
| benchmark | 227,035 | +13.52% | 0 | - | 237 |
| oracle | 217,788 | +8.89% | 0 | - | 233 |
| intramonth | 217,618 | +8.81% | 0 | - | 235 |
| random_hold | 212,646 | +6.32% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,211 | +5.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,823 | +3.91% | 3 | 67% | 414 |
| intraweek | 207,229 | +3.62% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,156 | +2.58% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,644 | -0.68% | 1 | 100% | 255 |
| snake_abs_conv | 198,456 | -0.77% | 1 | 100% | 255 |
| snake_viper_wild | 196,990 | -1.50% | 19 | 42% | 3,269 |
| snake_anaconda | 192,491 | -3.75% | 3 | 33% | 374 |
| snake_viper_tick | 192,389 | -3.81% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,556 | -13.22% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,568 (-4.22%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,224 | +0.54% |
| benchmark_smallcap | +639 | +0.31% |
| oracle | +534 | +0.25% |
| intramonth | +489 | +0.23% |
| snake_abs_exit | +446 | +0.21% |
| snake_viper_wild | +384 | +0.20% |
| unified | +364 | +0.16% |
| snake_viper_tick | +326 | +0.17% |
| snake_anaconda | +242 | +0.13% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| random_hold | -267 | -0.13% |
| intraweek | -321 | -0.15% |
| snake_abs_conv | -357 | -0.18% |
| snake_abs | -361 | -0.18% |
| snake_abs_exit_conv | -572 | -0.27% |
| gold | -888 | -0.51% |

Average per day so far: unified Rs +591, benchmark Rs +552, oracle Rs +363, intramonth Rs +360, random_hold Rs +258, snake_abs_exit Rs +244, snake_abs_exit_conv Rs +170, intraweek Rs +148, benchmark_smallcap Rs +115, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -73, snake_anaconda Rs -171, snake_viper_tick Rs -200, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -540

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.