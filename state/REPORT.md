# Paper trading report

Updated 2026-12-01 11:18 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,397 | +13.20% | 0 | - | 236 |
| benchmark | 226,155 | +13.08% | 0 | - | 237 |
| intramonth | 213,562 | +6.78% | 0 | - | 235 |
| oracle | 212,622 | +6.31% | 0 | - | 233 |
| random_hold | 211,019 | +5.51% | 15 | 73% | 1,219 |
| intraweek | 208,124 | +4.06% | 45 | 51% | 4,937 |
| snake_abs_exit | 206,994 | +3.50% | 2 | 50% | 345 |
| snake_abs_exit_conv | 206,798 | +3.40% | 3 | 67% | 385 |
| benchmark_smallcap | 204,596 | +2.30% | 0 | - | 237 |
| nifty_calls | 202,616 | +1.31% | 3 | 33% | 231 |
| snake_abs | 200,476 | +0.24% | 1 | 100% | 255 |
| snake_abs_conv | 200,281 | +0.14% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 198,509 | -0.74% | 17 | 47% | 2,973 |
| snake_viper_tick | 193,845 | -3.08% | 16 | 44% | 2,768 |
| snake_anaconda | 192,204 | -3.90% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,079 | -16.46% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,576 (-5.21%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_abs_exit | +2,995 | +1.47% |
| snake_viper_wild | +2,879 | +1.47% |
| snake_viper_tick | +2,852 | +1.49% |
| snake_abs | +1,629 | +0.82% |
| snake_abs_conv | +1,618 | +0.81% |
| snake_abs_exit_conv | +1,615 | +0.79% |
| benchmark_smallcap | +1,457 | +0.72% |
| snake_anaconda | +794 | +0.41% |
| random_hold | +480 | +0.23% |
| intraweek | +380 | +0.18% |
| unified | +231 | +0.10% |
| intramonth | +162 | +0.08% |
| oracle | +25 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -375 | -0.17% |
| gold | -1,315 | -0.78% |
| nifty_calls | -4,900 | -2.36% |

Average per day so far: unified Rs +600, benchmark Rs +594, intramonth Rs +308, oracle Rs +287, random_hold Rs +250, intraweek Rs +185, snake_abs_exit Rs +171, snake_abs_exit_conv Rs +166, benchmark_smallcap Rs +115, nifty_calls Rs +59, snake_abs Rs +11, snake_abs_conv Rs +7, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -41, snake_viper_tick Rs -187, snake_anaconda Rs -200, snake_nonews Rs -264, snake Rs -282, gold Rs -748

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.