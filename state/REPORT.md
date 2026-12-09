# Paper trading report

Updated 2026-12-09 14:28 IST. Model picks as of 2026-12-04. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 228,261 | +14.13% | 0 | - | 236 |
| benchmark | 226,186 | +13.09% | 0 | - | 237 |
| intramonth | 217,241 | +8.62% | 0 | - | 235 |
| oracle | 216,256 | +8.13% | 1 | 0% | 279 |
| random_hold | 212,984 | +6.49% | 15 | 73% | 1,219 |
| snake_abs_exit | 210,997 | +5.50% | 2 | 50% | 345 |
| intraweek | 208,279 | +4.14% | 50 | 52% | 5,474 |
| snake_abs_exit_conv | 207,626 | +3.81% | 3 | 67% | 414 |
| benchmark_smallcap | 205,817 | +2.91% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 198,582 | -0.71% | 1 | 100% | 255 |
| snake_abs_conv | 198,421 | -0.79% | 1 | 100% | 255 |
| snake_viper_wild | 195,269 | -2.37% | 19 | 42% | 3,269 |
| snake_anaconda | 191,743 | -4.13% | 3 | 33% | 374 |
| snake_viper_tick | 190,726 | -4.64% | 18 | 39% | 3,056 |
| nifty_calls | 189,461 | -5.27% | 4 | 25% | 255 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 173,260 | -13.37% | 0 | - | 237 |

Combined allocator (virtual): Rs 191,198 (-4.40%).

Profit on 2026-12-09:

| Strategy | Rs | % |
|:---|---:|---:|
| intraweek | +1,143 | +0.55% |
| benchmark_smallcap | +930 | +0.45% |
| random_hold | +422 | +0.20% |
| snake_abs_conv | +53 | +0.03% |
| snake_abs | +22 | +0.01% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| nifty_calls | +0 | +0.00% |
| snake_abs_exit_conv | -26 | -0.01% |
| snake_abs_exit | -33 | -0.02% |
| intramonth | -295 | -0.14% |
| gold | -427 | -0.25% |
| benchmark | -536 | -0.24% |
| unified | -539 | -0.23% |
| snake_anaconda | -540 | -0.28% |
| snake_viper_tick | -952 | -0.50% |
| snake_viper_wild | -990 | -0.51% |
| oracle | -1,237 | -0.57% |

Average per day so far: unified Rs +565, benchmark Rs +524, intramonth Rs +345, oracle Rs +325, random_hold Rs +260, snake_abs_exit Rs +234, intraweek Rs +166, snake_abs_exit_conv Rs +162, benchmark_smallcap Rs +126, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_abs Rs -30, snake_abs_conv Rs -34, snake_viper_wild Rs -113, snake_anaconda Rs -183, nifty_calls Rs -211, snake_nonews Rs -231, snake_viper_tick Rs -238, snake Rs -248, gold Rs -535

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.