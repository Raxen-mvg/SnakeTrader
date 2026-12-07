# Paper trading report

Updated 2026-12-07 12:07 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,268 | +14.13% | 0 | - | 236 |
| benchmark | 224,855 | +12.43% | 0 | - | 237 |
| intramonth | 216,771 | +8.39% | 0 | - | 235 |
| oracle | 216,512 | +8.26% | 0 | - | 233 |
| random_hold | 212,341 | +6.17% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,121 | +5.06% | 2 | 50% | 345 |
| snake_abs_exit_conv | 208,237 | +4.12% | 3 | 67% | 414 |
| intraweek | 207,189 | +3.60% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,013 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,950 | -0.53% | 1 | 100% | 255 |
| snake_abs_conv | 198,767 | -0.62% | 1 | 100% | 255 |
| snake_viper_wild | 197,184 | -1.41% | 19 | 42% | 3,269 |
| snake_viper_tick | 192,649 | -3.68% | 18 | 39% | 3,056 |
| snake_anaconda | 192,044 | -3.98% | 3 | 33% | 374 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,375 | -13.31% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,828 (-4.59%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,751 | +2.82% |
| oracle | +3,257 | +1.53% |
| random_hold | +1,373 | +0.65% |
| unified | +1,101 | +0.48% |
| intramonth | +684 | +0.32% |
| benchmark_smallcap | +224 | +0.11% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -69 | -0.03% |
| intraweek | -493 | -0.24% |
| snake_viper_tick | -1,001 | -0.52% |
| snake_viper_wild | -1,053 | -0.53% |
| snake_anaconda | -1,592 | -0.82% |
| snake_abs_exit_conv | -2,384 | -1.13% |
| snake_abs_conv | -2,638 | -1.31% |
| snake_abs | -2,643 | -1.31% |
| snake_abs_exit | -2,692 | -1.26% |

Average per day so far: unified Rs +589, benchmark Rs +518, intramonth Rs +349, oracle Rs +344, random_hold Rs +257, snake_abs_exit Rs +225, snake_abs_exit_conv Rs +183, intraweek Rs +150, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -23, snake_abs_conv Rs -27, snake_viper_wild Rs -70, snake_anaconda Rs -185, snake_viper_tick Rs -199, nifty_calls Rs -220, snake_nonews Rs -241, snake Rs -258, gold Rs -555

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.