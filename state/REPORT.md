# Paper trading report

Updated 2026-12-01 12:01 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,025 | +13.01% | 0 | - | 236 |
| benchmark | 225,887 | +12.94% | 0 | - | 237 |
| intramonth | 212,924 | +6.46% | 0 | - | 235 |
| oracle | 212,448 | +6.22% | 0 | - | 233 |
| random_hold | 211,330 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,443 | +4.22% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,225 | +3.61% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,806 | +3.40% | 3 | 67% | 385 |
| benchmark_smallcap | 204,405 | +2.20% | 0 | - | 237 |
| nifty_calls | 201,171 | +0.59% | 3 | 33% | 231 |
| snake_abs | 200,254 | +0.13% | 1 | 100% | 255 |
| snake_abs_conv | 200,059 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,580 | -0.71% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,914 | -3.04% | 16 | 44% | 2,768 |
| snake_anaconda | 192,049 | -3.98% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,342 | -16.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,311 (-5.34%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,226 | +1.58% |
| snake_viper_wild | +2,950 | +1.51% |
| snake_viper_tick | +2,921 | +1.53% |
| snake_abs_exit_conv | +1,624 | +0.79% |
| snake_abs | +1,407 | +0.71% |
| snake_abs_conv | +1,397 | +0.70% |
| benchmark_smallcap | +1,267 | +0.62% |
| random_hold | +791 | +0.38% |
| intraweek | +699 | +0.34% |
| snake_anaconda | +639 | +0.33% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -141 | -0.06% |
| oracle | -148 | -0.07% |
| intramonth | -476 | -0.22% |
| benchmark | -643 | -0.28% |
| gold | -1,052 | -0.62% |
| nifty_calls | -6,345 | -3.06% |

Average per day so far: unified Rs +591, benchmark Rs +588, intramonth Rs +294, oracle Rs +283, random_hold Rs +258, intraweek Rs +192, snake_abs_exit Rs +176, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +110, nifty_calls Rs +27, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -39, snake_viper_tick Rs -184, snake_anaconda Rs -204, snake_nonews Rs -264, snake Rs -282, gold Rs -742

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.