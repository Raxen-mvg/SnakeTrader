# Paper trading report

Updated 2026-12-07 13:01 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,147 | +14.07% | 0 | - | 236 |
| benchmark | 224,946 | +12.47% | 0 | - | 237 |
| oracle | 216,777 | +8.39% | 0 | - | 233 |
| intramonth | 216,657 | +8.33% | 0 | - | 235 |
| random_hold | 212,341 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 209,961 | +4.98% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,135 | +4.07% | 3 | 67% | 414 |
| intraweek | 207,003 | +3.50% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,192 | +2.10% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,586 | -0.21% | 1 | 100% | 255 |
| snake_abs_conv | 199,396 | -0.30% | 1 | 100% | 255 |
| snake_viper_wild | 195,633 | -2.18% | 19 | 42% | 3,269 |
| snake_anaconda | 192,165 | -3.92% | 3 | 33% | 374 |
| snake_viper_tick | 191,152 | -4.42% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,655 | -13.17% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,858 (-4.57%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +5,031 | +2.98% |
| oracle | +3,522 | +1.65% |
| random_hold | +1,373 | +0.65% |
| unified | +980 | +0.43% |
| intramonth | +570 | +0.26% |
| benchmark_smallcap | +404 | +0.20% |
| benchmark | +23 | +0.01% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -679 | -0.33% |
| snake_anaconda | -1,471 | -0.76% |
| snake_abs | -2,006 | -0.99% |
| snake_abs_conv | -2,008 | -1.00% |
| snake_abs_exit_conv | -2,486 | -1.18% |
| snake_viper_tick | -2,498 | -1.29% |
| snake_viper_wild | -2,604 | -1.31% |
| snake_abs_exit | -2,853 | -1.34% |

Average per day so far: unified Rs +586, benchmark Rs +520, oracle Rs +350, intramonth Rs +347, random_hold Rs +257, snake_abs_exit Rs +221, snake_abs_exit_conv Rs +181, intraweek Rs +146, benchmark_smallcap Rs +95, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -9, snake_abs_conv Rs -13, snake_viper_wild Rs -109, snake_anaconda Rs -182, nifty_calls Rs -220, snake_viper_tick Rs -239, snake_nonews Rs -241, snake Rs -258, gold Rs -549

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.