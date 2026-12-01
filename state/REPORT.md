# Paper trading report

Updated 2026-12-01 15:25 IST. Model picks as of 2026-11-27. Each strategy started with Rs 200,000 of fake money. Costs are Zerodha's published charges. Goal: +10% by 2026-10-31 (tracked, not traded on).

| Strategy | Equity (Rs) | Return | Closed trades | Win rate | Costs paid (Rs) |
|:---|---:|---:|---:|---:|---:|
| benchmark | 226,805 | +13.40% | 0 | - | 237 |
| unified | 226,441 | +13.22% | 0 | - | 236 |
| intramonth | 213,629 | +6.81% | 0 | - | 235 |
| oracle | 212,618 | +6.31% | 0 | - | 233 |
| random_hold | 212,384 | +6.19% | 15 | 73% | 1,219 |
| intraweek | 208,498 | +4.25% | 45 | 51% | 4,937 |
| snake_abs_exit | 208,184 | +4.09% | 2 | 50% | 345 |
| snake_abs_exit_conv | 207,445 | +3.72% | 3 | 67% | 385 |
| nifty_calls | 206,084 | +3.04% | 3 | 33% | 231 |
| benchmark_smallcap | 205,268 | +2.63% | 0 | - | 237 |
| snake_abs | 201,320 | +0.66% | 1 | 100% | 255 |
| snake_abs_conv | 201,115 | +0.56% | 1 | 100% | 255 |
| snake_viper_wild | 200,069 | +0.03% | 17 | 47% | 2,973 |
| intraday | 200,000 | +0.00% | 0 | - | 0 |
| gold_trend | 200,000 | +0.00% | 0 | - | 0 |
| statarb | 200,000 | +0.00% | 0 | - | 0 |
| snake_viper_tick | 195,349 | -2.33% | 16 | 44% | 2,768 |
| snake_anaconda | 192,767 | -3.62% | 3 | 33% | 374 |
| snake_nonews | 188,910 | -5.54% | 6 | 17% | 515 |
| snake | 187,855 | -6.07% | 6 | 17% | 518 |
| gold | 168,394 | -15.80% | 0 | - | 237 |

Combined allocator (virtual): Rs 190,177 (-4.91%).

Profit on 2026-12-01:

| Strategy | Rs | % |
|:---|---:|---:|
| snake_viper_wild | +4,438 | +2.27% |
| snake_viper_tick | +4,356 | +2.28% |
| snake_abs_exit | +4,185 | +2.05% |
| snake_abs | +2,473 | +1.24% |
| snake_abs_conv | +2,453 | +1.24% |
| snake_abs_exit_conv | +2,263 | +1.10% |
| benchmark_smallcap | +2,130 | +1.05% |
| random_hold | +1,845 | +0.88% |
| snake_anaconda | +1,357 | +0.71% |
| intraweek | +755 | +0.36% |
| benchmark | +275 | +0.12% |
| unified | +275 | +0.12% |
| intramonth | +229 | +0.11% |
| oracle | +22 | +0.01% |
| gold | +0 | +0.00% |
| intraday | +0 | +0.00% |
| statarb | +0 | +0.00% |
| gold_trend | +0 | +0.00% |
| snake | +0 | +0.00% |
| snake_nonews | +0 | +0.00% |
| nifty_calls | -1,432 | -0.69% |

Average per day so far: benchmark Rs +609, unified Rs +601, intramonth Rs +310, oracle Rs +287, random_hold Rs +281, snake_abs_exit Rs +200, intraweek Rs +193, snake_abs_exit_conv Rs +182, nifty_calls Rs +138, benchmark_smallcap Rs +132, snake_abs Rs +31, snake_abs_conv Rs +27, snake_viper_wild Rs +2, gold_trend Rs +0, intraday Rs +0, statarb Rs +0, snake_viper_tick Rs -141, snake_anaconda Rs -185, snake_nonews Rs -264, snake Rs -282, gold Rs -718

Option results are SIMULATED (Black-Scholes on the real Nifty level), not real option prices.