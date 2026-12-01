# Paper trading report

Updated 2026-12-01 10:10 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,860 | +13.43% | 0 | - | 236 |
| benchmark | 226,530 | +13.27% | 0 | - | 237 |
| intramonth | 214,018 | +7.01% | 0 | - | 235 |
| oracle | 213,021 | +6.51% | 0 | - | 233 |
| random_hold | 211,337 | +5.67% | 15 | 73% | 1,219 |
| intraweek | 208,547 | +4.27% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,523 | +3.26% | 3 | 67% | 385 |
| snake_abs_exit | 206,367 | +3.18% | 2 | 50% | 345 |
| nifty_calls | 204,873 | +2.44% | 3 | 33% | 231 |
| benchmark_smallcap | 204,797 | +2.40% | 0 | - | 237 |
| snake_abs | 200,244 | +0.12% | 1 | 100% | 255 |
| snake_abs_conv | 200,057 | +0.03% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,422 | -0.29% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,725 | -2.64% | 16 | 44% | 2,768 |
| snake_anaconda | 192,695 | -3.65% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,293 | -16.35% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,052 (-4.97%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,792 | +1.94% |
| snake_viper_tick | +3,732 | +1.95% |
| snake_abs_exit | +2,368 | +1.16% |
| benchmark_smallcap | +1,659 | +0.82% |
| snake_abs | +1,397 | +0.70% |
| snake_abs_conv | +1,395 | +0.70% |
| snake_abs_exit_conv | +1,340 | +0.65% |
| snake_anaconda | +1,285 | +0.67% |
| intraweek | +803 | +0.39% |
| random_hold | +797 | +0.38% |
| unified | +694 | +0.31% |
| intramonth | +618 | +0.29% |
| oracle | +424 | +0.20% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -0 | -0.00% |
| gold | -1,101 | -0.65% |
| nifty_calls | -2,643 | -1.27% |

Average per day so far: unified Rs +610, benchmark Rs +603, intramonth Rs +319, oracle Rs +296, random_hold Rs +258, intraweek Rs +194, snake_abs_exit_conv Rs +159, snake_abs_exit Rs +155, benchmark_smallcap Rs +120, nifty_calls Rs +111, snake_abs Rs +6, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -16, snake_viper_tick Rs -160, snake_anaconda Rs -187, snake_nonews Rs -264, snake Rs -282, gold Rs -743

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.