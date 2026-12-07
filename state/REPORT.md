# Paper trading report

Updated 2026-12-07 11:40 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,078 | +14.04% | 0 | - | 236 |
| benchmark | 225,030 | +12.52% | 0 | - | 237 |
| intramonth | 216,436 | +8.22% | 0 | - | 235 |
| oracle | 216,210 | +8.11% | 0 | - | 233 |
| random_hold | 213,069 | +6.53% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,011 | +5.00% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,755 | +3.88% | 3 | 67% | 414 |
| intraweek | 207,443 | +3.72% | 50 | 52% | 5,474 |
| benchmark_smallcap | 204,013 | +2.01% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,906 | -0.55% | 1 | 100% | 255 |
| snake_abs_conv | 198,725 | -0.64% | 1 | 100% | 255 |
| snake_viper_wild | 195,818 | -2.09% | 19 | 42% | 3,269 |
| snake_anaconda | 192,030 | -3.98% | 3 | 33% | 374 |
| snake_viper_tick | 191,311 | -4.34% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,359 | -13.32% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,768 (-4.62%).

Profit on 2026-12-07:

| Strategy | Rs | % |
|:---|---:|---:|
| gold | +4,735 | +2.81% |
| oracle | +2,955 | +1.39% |
| random_hold | +2,101 | +1.00% |
| unified | +910 | +0.40% |
| intramonth | +348 | +0.16% |
| benchmark_smallcap | +224 | +0.11% |
| benchmark | +107 | +0.05% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| intraweek | -239 | -0.12% |
| snake_anaconda | -1,606 | -0.83% |
| snake_viper_tick | -2,339 | -1.21% |
| snake_viper_wild | -2,419 | -1.22% |
| snake_abs_conv | -2,680 | -1.33% |
| snake_abs | -2,687 | -1.33% |
| snake_abs_exit | -2,803 | -1.32% |
| snake_abs_exit_conv | -2,866 | -1.36% |

Average per day so far: unified Rs +585, benchmark Rs +521, intramonth Rs +342, oracle Rs +338, random_hold Rs +272, snake_abs_exit Rs +222, snake_abs_exit_conv Rs +172, intraweek Rs +155, benchmark_smallcap Rs +91, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -24, snake_abs_conv Rs -28, snake_viper_wild Rs -105, snake_anaconda Rs -185, nifty_calls Rs -220, snake_viper_tick Rs -235, snake_nonews Rs -241, snake Rs -258, gold Rs -555

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.