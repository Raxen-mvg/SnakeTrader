# Paper trading report

Updated 2026-12-01 11:58 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 225,968 | +12.98% | 0 | - | 236 |
| benchmark | 225,918 | +12.96% | 0 | - | 237 |
| intramonth | 212,887 | +6.44% | 0 | - | 235 |
| oracle | 212,774 | +6.39% | 0 | - | 233 |
| random_hold | 211,213 | +5.61% | 15 | 73% | 1,219 |
| intraweek | 208,368 | +4.18% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,286 | +3.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,827 | +3.41% | 3 | 67% | 385 |
| benchmark_smallcap | 204,383 | +2.19% | 0 | - | 237 |
| nifty_calls | 201,371 | +0.69% | 3 | 33% | 231 |
| snake_abs | 200,251 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,055 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,640 | -0.18% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,937 | -2.53% | 16 | 44% | 2,768 |
| snake_anaconda | 192,238 | -3.88% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,375 | -16.31% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,345 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,010 | +2.05% |
| snake_viper_tick | +3,944 | +2.06% |
| snake_abs_exit | +3,287 | +1.61% |
| snake_abs_exit_conv | +1,644 | +0.80% |
| snake_abs | +1,403 | +0.71% |
| snake_abs_conv | +1,393 | +0.70% |
| benchmark_smallcap | +1,244 | +0.61% |
| snake_anaconda | +828 | +0.43% |
| random_hold | +674 | +0.32% |
| intraweek | +625 | +0.30% |
| oracle | +178 | +0.08% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -198 | -0.09% |
| intramonth | -513 | -0.24% |
| benchmark | -612 | -0.27% |
| gold | -1,019 | -0.60% |
| nifty_calls | -6,145 | -2.96% |

Average per day so far: unified Rs +590, benchmark Rs +589, intramonth Rs +293, oracle Rs +290, random_hold Rs +255, intraweek Rs +190, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +167, benchmark_smallcap Rs +110, nifty_calls Rs +31, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -10, snake_viper_tick Rs -153, snake_anaconda Rs -199, snake_nonews Rs -264, snake Rs -282, gold Rs -741

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.