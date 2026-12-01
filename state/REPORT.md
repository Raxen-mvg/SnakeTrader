# Paper trading report

Updated 2026-12-01 11:46 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,074 | +13.04% | 0 | - | 236 |
| benchmark | 225,864 | +12.93% | 0 | - | 237 |
| intramonth | 213,069 | +6.53% | 0 | - | 235 |
| oracle | 212,408 | +6.20% | 0 | - | 233 |
| random_hold | 211,362 | +5.68% | 15 | 73% | 1,219 |
| intraweek | 208,467 | +4.23% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,281 | +3.64% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,838 | +3.42% | 3 | 67% | 385 |
| benchmark_smallcap | 204,394 | +2.20% | 0 | - | 237 |
| nifty_calls | 201,031 | +0.52% | 3 | 33% | 231 |
| snake_abs | 200,303 | +0.15% | 1 | 100% | 255 |
| snake_abs_conv | 200,111 | +0.06% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,567 | -0.72% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,901 | -3.05% | 16 | 44% | 2,768 |
| snake_anaconda | 192,068 | -3.97% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,210 | -16.39% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,330 (-5.34%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +3,282 | +1.61% |
| snake_viper_wild | +2,937 | +1.50% |
| snake_viper_tick | +2,909 | +1.52% |
| snake_abs_exit_conv | +1,656 | +0.81% |
| snake_abs | +1,456 | +0.73% |
| snake_abs_conv | +1,448 | +0.73% |
| benchmark_smallcap | +1,256 | +0.62% |
| random_hold | +823 | +0.39% |
| intraweek | +724 | +0.35% |
| snake_anaconda | +658 | +0.34% |
| snake | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| unified | -92 | -0.04% |
| oracle | -188 | -0.09% |
| intramonth | -331 | -0.15% |
| benchmark | -666 | -0.29% |
| gold | -1,184 | -0.70% |
| nifty_calls | -6,485 | -3.12% |

Average per day so far: unified Rs +593, benchmark Rs +588, intramonth Rs +297, oracle Rs +282, random_hold Rs +258, intraweek Rs +192, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +167, benchmark_smallcap Rs +110, nifty_calls Rs +23, snake_abs Rs +7, snake_abs_conv Rs +3, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -40, snake_viper_tick Rs -185, snake_anaconda Rs -203, snake_nonews Rs -264, snake Rs -282, gold Rs -745

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.