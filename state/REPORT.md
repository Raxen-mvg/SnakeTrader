# Paper trading report

Updated 2026-12-01 12:31 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,721 | +13.36% | 0 | - | 237 |
| unified | 226,097 | +13.05% | 0 | - | 236 |
| intramonth | 213,080 | +6.54% | 0 | - | 235 |
| oracle | 212,647 | +6.32% | 0 | - | 233 |
| random_hold | 211,375 | +5.69% | 15 | 73% | 1,219 |
| intraweek | 208,670 | +4.33% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,399 | +3.70% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,879 | +3.44% | 3 | 67% | 385 |
| nifty_calls | 205,795 | +2.90% | 3 | 33% | 231 |
| benchmark_smallcap | 204,663 | +2.33% | 0 | - | 237 |
| snake_abs | 200,219 | +0.11% | 1 | 100% | 255 |
| snake_abs_conv | 200,024 | +0.01% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,858 | -0.07% | 17 | 47% | 2,973 |
| snake_viper_tick | 195,148 | -2.43% | 16 | 44% | 2,768 |
| snake_anaconda | 192,284 | -3.86% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,687 | -16.16% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,810 (-5.09%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,227 | +2.16% |
| snake_viper_tick | +4,155 | +2.18% |
| snake_abs_exit | +3,400 | +1.67% |
| snake_abs_exit_conv | +1,697 | +0.83% |
| benchmark_smallcap | +1,525 | +0.75% |
| snake_abs | +1,372 | +0.69% |
| snake_abs_conv | +1,362 | +0.69% |
| intraweek | +927 | +0.45% |
| snake_anaconda | +874 | +0.46% |
| random_hold | +835 | +0.40% |
| benchmark | +191 | +0.08% |
| oracle | +51 | +0.02% |
| intraday | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -69 | -0.03% |
| intramonth | -320 | -0.15% |
| gold | -707 | -0.42% |
| nifty_calls | -1,722 | -0.83% |

Average per day so far: benchmark Rs +607, unified Rs +593, intramonth Rs +297, oracle Rs +287, random_hold Rs +259, intraweek Rs +197, snake_abs_exit Rs +180, snake_abs_exit_conv Rs +168, nifty_calls Rs +132, benchmark_smallcap Rs +117, snake_abs Rs +5, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -4, snake_viper_tick Rs -147, snake_anaconda Rs -198, snake_nonews Rs -264, snake Rs -282, gold Rs -734

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.