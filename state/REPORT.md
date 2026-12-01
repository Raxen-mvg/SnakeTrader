# Paper trading report

Updated 2026-12-01 10:53 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,408 | +13.20% | 0 | - | 236 |
| benchmark | 226,040 | +13.02% | 0 | - | 237 |
| intramonth | 213,691 | +6.84% | 0 | - | 235 |
| oracle | 213,064 | +6.53% | 0 | - | 233 |
| random_hold | 211,354 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,296 | +4.15% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,601 | +3.80% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,494 | +3.75% | 3 | 67% | 385 |
| benchmark_smallcap | 204,764 | +2.38% | 0 | - | 237 |
| nifty_calls | 202,303 | +1.15% | 3 | 33% | 231 |
| snake_abs | 201,217 | +0.61% | 1 | 100% | 255 |
| snake_abs_conv | 201,030 | +0.52% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,862 | -0.07% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,153 | -2.42% | 16 | 44% | 2,768 |
| snake_anaconda | 193,162 | -3.42% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,079 | -16.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,741 (-5.13%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,232 | +2.16% |
| snake_viper_tick | +4,160 | +2.18% |
| snake_abs_exit | +3,602 | +1.77% |
| snake_abs | +2,370 | +1.19% |
| snake_abs_conv | +2,368 | +1.19% |
| snake_abs_exit_conv | +2,312 | +1.13% |
| snake_anaconda | +1,752 | +0.92% |
| benchmark_smallcap | +1,625 | +0.80% |
| random_hold | +815 | +0.39% |
| intraweek | +552 | +0.27% |
| oracle | +467 | +0.22% |
| intramonth | +291 | +0.14% |
| unified | +242 | +0.11% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -490 | -0.22% |
| gold | -1,315 | -0.78% |
| nifty_calls | -5,213 | -2.51% |

Average per day so far: unified Rs +600, benchmark Rs +592, intramonth Rs +311, oracle Rs +297, random_hold Rs +258, intraweek Rs +189, snake_abs_exit Rs +185, snake_abs_exit_conv Rs +183, benchmark_smallcap Rs +119, nifty_calls Rs +52, snake_abs Rs +29, snake_abs_conv Rs +25, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -4, snake_viper_tick Rs -147, snake_anaconda Rs -175, snake_nonews Rs -264, snake Rs -282, gold Rs -748

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.