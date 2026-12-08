# Paper trading report

Updated 2026-12-08 14:22 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,831 | +14.42% | 0 | - | 236 |
| benchmark | 226,958 | +13.48% | 0 | - | 237 |
| oracle | 217,637 | +8.82% | 0 | - | 233 |
| intramonth | 217,451 | +8.73% | 0 | - | 235 |
| random_hold | 212,472 | +6.24% | 15 | 73% | 1,219 |
| snake_abs_exit | 211,272 | +5.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,843 | +3.92% | 3 | 67% | 414 |
| intraweek | 207,051 | +3.53% | 50 | 52% | 5,474 |
| benchmark_smallcap | 205,190 | +2.60% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,635 | -0.68% | 1 | 100% | 255 |
| snake_abs_conv | 198,447 | -0.78% | 1 | 100% | 255 |
| snake_viper_wild | 196,974 | -1.51% | 19 | 42% | 3,269 |
| snake_anaconda | 192,473 | -3.76% | 3 | 33% | 374 |
| snake_viper_tick | 192,370 | -3.81% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,622 | -13.19% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,451 (-4.27%).

Profit on 2026-12-08:

| Strategy | Rs | % |
|:---|---:|---:|
| benchmark | +1,148 | +0.51% |
| benchmark_smallcap | +673 | +0.33% |
| snake_abs_exit | +507 | +0.24% |
| oracle | +384 | +0.18% |
| snake_viper_wild | +368 | +0.19% |
| intramonth | +322 | +0.15% |
| snake_viper_tick | +308 | +0.16% |
| snake_anaconda | +225 | +0.12% |
| unified | +224 | +0.10% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_conv | -366 | -0.18% |
| snake_abs | -370 | -0.19% |
| random_hold | -441 | -0.21% |
| intraweek | -499 | -0.24% |
| snake_abs_exit_conv | -552 | -0.27% |
| gold | -822 | -0.47% |

Average per day so far: unified Rs +588, benchmark Rs +550, oracle Rs +360, intramonth Rs +356, random_hold Rs +255, snake_abs_exit Rs +245, snake_abs_exit_conv Rs +171, intraweek Rs +144, benchmark_smallcap Rs +115, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -29, snake_abs_conv Rs -34, snake_viper_wild Rs -74, snake_anaconda Rs -171, snake_viper_tick Rs -201, nifty_calls Rs -215, snake_nonews Rs -236, snake Rs -253, gold Rs -538

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.