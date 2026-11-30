# Paper trading report

Updated 2026-11-30 13:43 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,224 | +13.11% | 0 | - | 237 |
| unified | 226,105 | +13.05% | 0 | - | 236 |
| intramonth | 213,439 | +6.72% | 0 | - | 235 |
| oracle | 213,223 | +6.61% | 0 | - | 233 |
| random_hold | 210,807 | +5.40% | 14 | 71% | 1,093 |
| intraweek | 207,920 | +3.96% | 45 | 51% | 4,937 |
| nifty_calls | 206,449 | +3.22% | 3 | 33% | 231 |
| snake_abs_exit_conv | 205,778 | +2.89% | 2 | 50% | 345 |
| snake_abs_exit | 204,766 | +2.38% | 2 | 50% | 345 |
| benchmark_smallcap | 203,295 | +1.65% | 0 | - | 237 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_abs | 199,643 | -0.18% | 1 | 100% | 255 |
| snake_abs_conv | 199,455 | -0.27% | 1 | 100% | 255 |
| snake_viper_wild | 196,616 | -1.69% | 17 | 47% | 2,973 |
| snake_anaconda | 192,213 | -3.89% | 3 | 33% | 374 |
| snake_viper_tick | 191,944 | -4.03% | 16 | 44% | 2,768 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 169,019 | -15.49% | 0 | - | 237 |

Combined allocator (virtual): Rs 189,928 (-5.04%).

Profit on 2026-11-30:

| Strategy | Rs | % |
|:---|---:|---:|
| nifty_calls | +4,613 | +2.29% |
| snake_viper_wild | +3,761 | +1.95% |
| benchmark | +2,785 | +1.25% |
| unified | +2,640 | +1.18% |
| snake_viper_tick | +2,366 | +1.25% |
| intramonth | +2,277 | +1.08% |
| benchmark_smallcap | +1,850 | +0.92% |
| oracle | +1,623 | +0.77% |
| snake_abs_exit | +472 | +0.23% |
| intraweek | +24 | +0.01% |
| intraday | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| statarb | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_abs_conv | -58 | -0.03% |
| snake_abs | -61 | -0.03% |
| random_hold | -559 | -0.26% |
| snake_abs_exit_conv | -757 | -0.37% |
| snake_anaconda | -811 | -0.42% |
| gold | -1,611 | -0.94% |

Average per day so far: benchmark Rs +610, unified Rs +607, intramonth Rs +313, oracle Rs +308, random_hold Rs +251, intraweek Rs +184, nifty_calls Rs +150, snake_abs_exit_conv Rs +144, snake_abs_exit Rs +119, benchmark_smallcap Rs +84, statarb Rs +0, gold_trend Rs +0, intraday Rs +0, snake_abs Rs -9, snake_abs_conv Rs -14, snake_viper_wild Rs -97, snake_anaconda Rs -205, snake_viper_tick Rs -252, snake_nonews Rs -270, snake Rs -289, gold Rs -720

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.