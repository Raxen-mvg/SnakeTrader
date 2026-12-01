# Paper trading report

Updated 2026-12-01 11:49 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,025 | +13.01% | 0 | - | 236 |
| benchmark | 225,834 | +12.92% | 0 | - | 237 |
| intramonth | 213,021 | +6.51% | 0 | - | 235 |
| oracle | 212,678 | +6.34% | 0 | - | 233 |
| random_hold | 211,320 | +5.66% | 15 | 73% | 1,219 |
| intraweek | 208,469 | +4.23% | 45 | 51% | 4,937 |
| snake_abs_exit | 207,296 | +3.65% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,805 | +3.40% | 3 | 67% | 385 |
| benchmark_smallcap | 204,315 | +2.16% | 0 | - | 237 |
| nifty_calls | 200,996 | +0.50% | 3 | 33% | 231 |
| snake_abs | 200,236 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,043 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,572 | -0.21% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,871 | -2.56% | 16 | 44% | 2,768 |
| snake_anaconda | 192,193 | -3.90% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,342 | -16.33% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,343 (-5.33%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,942 | +2.02% |
| snake_viper_tick | +3,878 | +2.03% |
| snake_abs_exit | +3,297 | +1.62% |
| snake_abs_exit_conv | +1,622 | +0.79% |
| snake_abs | +1,388 | +0.70% |
| snake_abs_conv | +1,380 | +0.69% |
| benchmark_smallcap | +1,177 | +0.58% |
| snake_anaconda | +783 | +0.41% |
| random_hold | +781 | +0.37% |
| intraweek | +725 | +0.35% |
| oracle | +82 | +0.04% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| statarb | +0 | +0.00% |
| unified | -141 | -0.06% |
| intramonth | -379 | -0.18% |
| benchmark | -696 | -0.31% |
| gold | -1,052 | -0.62% |
| nifty_calls | -6,520 | -3.14% |

Average per day so far: unified Rs +591, benchmark Rs +587, intramonth Rs +296, oracle Rs +288, random_hold Rs +257, intraweek Rs +192, snake_abs_exit Rs +178, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +108, nifty_calls Rs +23, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -12, snake_viper_tick Rs -155, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -742

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.