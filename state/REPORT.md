# Paper trading report

Updated 2026-12-01 09:17 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,346 | +13.17% | 0 | - | 237 |
| unified | 225,692 | +12.85% | 0 | - | 236 |
| intramonth | 213,056 | +6.53% | 0 | - | 235 |
| oracle | 212,825 | +6.41% | 0 | - | 233 |
| random_hold | 211,360 | +5.68% | 14 | 71% | 1,093 |
| intraweek | 207,846 | +3.92% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 204,992 | +2.50% | 2 | 50% | 345 |
| nifty_calls | 204,790 | +2.40% | 3 | 33% | 231 |
| snake_abs_exit | 204,766 | +2.38% | 2 | 50% | 345 |
| benchmark_smallcap | 204,136 | +2.07% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,859 | -0.57% | 1 | 100% | 255 |
| snake_abs_conv | 198,662 | -0.67% | 1 | 100% | 255 |
| snake_viper_wild | 198,384 | -0.81% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,717 | -3.14% | 16 | 44% | 2,768 |
| snake_anaconda | 191,209 | -4.39% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 166,997 | -16.50% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,510 (-5.25%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +2,754 | +1.41% |
| snake_viper_tick | +2,725 | +1.43% |
| benchmark_smallcap | +998 | +0.49% |
| random_hold | +821 | +0.39% |
| snake_abs_exit | +767 | +0.38% |
| oracle | +228 | +0.11% |
| intraweek | +103 | +0.05% |
| snake_abs | +11 | +0.01% |
| intraday | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_abs_conv | -1 | -0.00% |
| benchmark | -184 | -0.08% |
| snake_abs_exit_conv | -191 | -0.09% |
| snake_anaconda | -201 | -0.10% |
| intramonth | -343 | -0.16% |
| unified | -474 | -0.21% |
| gold | -1,397 | -0.83% |
| nifty_calls | -2,726 | -1.31% |

Average per day so far: benchmark Rs +599, unified Rs +584, intramonth Rs +297, oracle Rs +291, random_hold Rs +258, intraweek Rs +178, snake_abs_exit_conv Rs +122, snake_abs_exit Rs +116, nifty_calls Rs +109, benchmark_smallcap Rs +103, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -27, snake_abs_conv Rs -33, snake_viper_wild Rs -45, snake_viper_tick Rs -190, snake_anaconda Rs -225, snake_nonews Rs -264, snake Rs -282, gold Rs -750

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.