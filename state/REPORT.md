# Paper trading report

Updated 2026-12-01 10:07 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| unified | 226,510 | +13.26% | 0 | - | 236 |
| benchmark | 226,469 | +13.23% | 0 | - | 237 |
| intramonth | 213,757 | +6.88% | 0 | - | 235 |
| oracle | 212,989 | +6.49% | 0 | - | 233 |
| random_hold | 211,195 | +5.60% | 15 | 73% | 1,219 |
| intraweek | 208,300 | +4.15% | 45 | 51% | 4,937 |
| snake_abs_exit_conv | 206,525 | +3.26% | 3 | 67% | 385 |
| snake_abs_exit | 206,366 | +3.18% | 2 | 50% | 345 |
| benchmark_smallcap | 204,786 | +2.39% | 0 | - | 237 |
| nifty_calls | 204,514 | +2.26% | 3 | 33% | 231 |
| snake_abs | 200,224 | +0.11% | 1 | 100% | 255 |
| snake_abs_conv | 200,037 | +0.02% | 1 | 100% | 255 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_wild | 199,422 | -0.29% | 17 | 47% | 2,973 |
| snake_viper_tick | 194,725 | -2.64% | 16 | 44% | 2,768 |
| snake_anaconda | 192,675 | -3.66% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 167,128 | -16.44% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,883 (-5.06%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +3,792 | +1.94% |
| snake_viper_tick | +3,732 | +1.95% |
| snake_abs_exit | +2,367 | +1.16% |
| benchmark_smallcap | +1,648 | +0.81% |
| snake_abs | +1,376 | +0.69% |
| snake_abs_conv | +1,374 | +0.69% |
| snake_abs_exit_conv | +1,342 | +0.65% |
| snake_anaconda | +1,265 | +0.66% |
| random_hold | +656 | +0.31% |
| intraweek | +557 | +0.27% |
| oracle | +392 | +0.18% |
| intramonth | +357 | +0.17% |
| unified | +344 | +0.15% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| benchmark | -61 | -0.03% |
| gold | -1,266 | -0.75% |
| nifty_calls | -3,003 | -1.45% |

Average per day so far: unified Rs +603, benchmark Rs +602, intramonth Rs +313, oracle Rs +295, random_hold Rs +254, intraweek Rs +189, snake_abs_exit_conv Rs +159, snake_abs_exit Rs +155, benchmark_smallcap Rs +120, nifty_calls Rs +103, snake_abs Rs +5, snake_abs_conv Rs +1, gold_trend Rs +0, statarb Rs +0, intraday Rs +0, snake_viper_wild Rs -16, snake_viper_tick Rs -160, snake_anaconda Rs -188, snake_nonews Rs -264, snake Rs -282, gold Rs -747

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.